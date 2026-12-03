# Mpatch Debug Report

> **Note:** This report has been partially anonymized. Please review for any remaining sensitive information before sharing.

- **Mpatch Version:** `1.8.1`
- **OS:** `linux`
- **Architecture:** `x86_64`
- **Timestamp (Unix):** `1796324300`

## Command Line

```sh
mpatch -vvvv --dry-run <INPUT_FILE> <TARGET_DIR>
```

## Input Patch File

````markdown
--- a/nv-linux.h
+++ b/nv-linux.h
@@ -1702,11 +1702,19 @@
 typedef struct nv_work_s {
     nv_task_t task;
     void *data;
 } nv_work_t;
 
-#define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)
-#define NV_TASKQUEUE_FLUSH()                           \
-    flush_scheduled_work();
+int NV_API_CALL nv_workqueue_init(void);
+void NV_API_CALL nv_workqueue_shutdown(void);
+int NV_API_CALL nv_workqueue_schedule(nv_task_t *work);
+void NV_API_CALL nv_workqueue_complete(void);
+void NV_API_CALL nv_workqueue_flush(void);
+
+int nvidia_340xx_wq_queue(nv_task_t *work);
+void nvidia_340xx_wq_flush(void);
+
+#define NV_TASKQUEUE_SCHEDULE(work) nv_workqueue_schedule(work)
+#define NV_TASKQUEUE_FLUSH() nv_workqueue_flush()
 #if (NV_INIT_WORK_ARGUMENT_COUNT == 2)
 #define NV_TASKQUEUE_INIT(tq,handler,data)             \
     {                                                  \
--- a/nv.h
+++ b/nv.h
@@ -388,5 +388,6 @@
 #define NV_FLAG_SKIP_CFG_CHECK         0x2000
 #define NV_FLAG_UNBIND_LOCK            0x4000
+#define NV_FLAG_GVI_STOPPING           0x8000
 
 #define NV_PM_ACPI_HIBERNATE    0x0001
 #define NV_PM_ACPI_STANDBY      0x0002
--- a/Makefile
+++ b/Makefile
@@ -205,5 +205,15 @@
 src ?= .
 include $(src)/nvidia-modules-common.mk
+
+# Build the helper once for a normal module, or alongside the frontend in
+# multiple-instance mode. Do not rebuild it concurrently for every instance.
+ifeq ($(NV_MODULE_SUFFIX),)
+obj-m += nvidia-340xx-wq.o
+nvidia-340xx-wq-y := nv-workqueue.o
+else ifeq ($(NV_MODULE_SUFFIX),frontend)
+obj-m += nvidia-340xx-wq.o
+nvidia-340xx-wq-y := nv-workqueue.o
+endif
 
 #
 # Generate multiple targets at runtime depending on the items present in
--- a/nvidia-modules-common.mk
+++ b/nvidia-modules-common.mk
@@ -127,4 +127,8 @@
 MODULE_OBJECT := $(MODULE_NAME).ko
+NVIDIA_MODULE_OBJECTS := $(MODULE_OBJECT)
+ifeq ($(MODULE_BASENAME),nvidia)
+NVIDIA_MODULE_OBJECTS += nvidia-340xx-wq.ko
+endif
 
 ifneq ($(KERNELRELEASE),)
 # Begin of Kbuild section
@@ -316,9 +320,9 @@
 # Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA
 # kernel module case only the specified module is built and signed.
 #
 
-module-sign: $(MODULE_OBJECT)
-	$(NVQ)if [ -z "$(MODSECKEY)" ] || [ -z "$(MODPUBKEY)" ]; then \
+module-sign: module
+	$(NVQ)if [ -z "$(MODSECKEY)" ] || [ -z "$(MODPUBKEY)" ]; then \
 	 echo "ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!"; \
 	 exit 1; \
 	elif ! [ -f "$(MODSECKEY)" ]; then \
@@ -334,12 +338,14 @@
 	HASH=$(CONFIG_MODULE_SIG_HASH); \
+	HASH_RC=0; \
  if [ -z "$$HASH" ]; then \
 	 HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\"//g); \
+	 HASH_RC=$$?; \
 	fi; \
-	if [ $$? -eq 0 ] && [ -n $$HASH ]; then \
-	 "$(MOD_SIGN_CMD)" $$HASH "$(MODSECKEY)" "$(MODPUBKEY)" \
- "$(MODULE_OBJECT)"; \
-	 if [ $$? -eq 0 ]; then \
-	 exit 0; \
-	 fi; \
-	fi; \
-	"$(MOD_SIGN_CMD)" "$(MODSECKEY)" "$(MODPUBKEY)" $(MODULE_OBJECT)
+	for MODULE in $(NVIDIA_MODULE_OBJECTS); do \
+	 if [ $$HASH_RC -eq 0 ] && [ -n "$$HASH" ]; then \
+	  if "$(MOD_SIGN_CMD)" "$$HASH" "$(MODSECKEY)" "$(MODPUBKEY)" "$$MODULE"; then \
+	   continue; \
+	  fi; \
+	 fi; \
+	 "$(MOD_SIGN_CMD)" "$(MODSECKEY)" "$(MODPUBKEY)" "$$MODULE" || exit $$?; \
+	done
@@ -350,4 +356,4 @@
 module-install: suser-sanity-check module
 	$(NVQ)mkdir -p $(MODULE_ROOT)/video; \
-	install -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \
+	install -m 0664 -o root -g root $(NVIDIA_MODULE_OBJECTS) $(MODULE_ROOT)/video; \
 	PATH="$(PATH):/bin:/sbin" depmod -a
@@ -394,3 +400,4 @@
 	$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)
 	$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags
+	$(NVQ)$(RM) -f nv-workqueue.o
 	$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*
--- a/dkms.conf
+++ b/dkms.conf
@@ -10,3 +10,6 @@
 DEST_MODULE_LOCATION[1]="/kernel/drivers/video"
 MAKE[0]+="; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm module KERNEL_UNAME=${kernelver} KBUILD_EXTMOD=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build/uvm"
 clean+="; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm clean"
+BUILT_MODULE_NAME[2]="nvidia-340xx-wq"
+BUILT_MODULE_LOCATION[2]="."
+DEST_MODULE_LOCATION[2]="/kernel/drivers/video"
--- a/os-interface.c
+++ b/os-interface.c
@@ -9,6 +9,13 @@
  */
 
 #define  __NO_VERSION__
+#include <linux/atomic.h>
+#include <linux/errno.h>
+#include <linux/spinlock.h>
+#include <linux/version.h>
+#include <linux/wait.h>
+#include <linux/workqueue.h>
+
 #include "nv-misc.h"
 
 #include "os-interface.h"
@@ -664,4 +671,9 @@
 
 
 
+static DEFINE_SPINLOCK(nv_workqueue_state_lock);
+static DECLARE_WAIT_QUEUE_HEAD(nv_workqueue_wait_queue);
+static atomic_t nv_workqueue_pending = ATOMIC_INIT(0);
+static NvBool nv_workqueue_accepting = NV_FALSE;
+
 #define MAX_ERROR_STRING 512
@@ -1018,6 +1030,104 @@
     }
 }
 
+/*
+ * Keep NVIDIA work on a private queue. Flushing a system-wide workqueue can
+ * wait for unrelated kernel work and can introduce lock-ordering problems.
+ */
+static void nv_workqueue_flush_private_queue(void)
+{
+    nvidia_340xx_wq_flush();
+}
+
+int NV_API_CALL nv_workqueue_init(void)
+{
+    unsigned long flags;
+    int status = 0;
+
+    spin_lock_irqsave(&nv_workqueue_state_lock, flags);
+
+    if (nv_workqueue_accepting ||
+        atomic_read(&nv_workqueue_pending) != 0)
+    {
+        status = -EBUSY;
+    }
+    else
+    {
+        nv_workqueue_accepting = NV_TRUE;
+    }
+
+    spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);
+
+    return status;
+}
+
+void NV_API_CALL nv_workqueue_shutdown(void)
+{
+    unsigned long flags;
+
+    for (;;)
+    {
+        wait_event(nv_workqueue_wait_queue,
+                   atomic_read(&nv_workqueue_pending) == 0);
+
+        spin_lock_irqsave(&nv_workqueue_state_lock, flags);
+
+        if (atomic_read(&nv_workqueue_pending) == 0)
+        {
+            nv_workqueue_accepting = NV_FALSE;
+            spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);
+            break;
+        }
+
+        spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);
+    }
+
+    nv_workqueue_flush_private_queue();
+}
+
+int NV_API_CALL nv_workqueue_schedule(nv_task_t *work)
+{
+    unsigned long flags;
+    int queued;
+    int wake = 0;
+
+    spin_lock_irqsave(&nv_workqueue_state_lock, flags);
+
+    if (!nv_workqueue_accepting)
+    {
+        spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);
+        return 0;
+    }
+
+    atomic_inc(&nv_workqueue_pending);
+
+    /* Queue before releasing the lock so shutdown cannot miss this item. */
+    queued = nvidia_340xx_wq_queue(work);
+    if (!queued)
+        wake = atomic_dec_and_test(&nv_workqueue_pending);
+
+    spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);
+
+    if (wake)
+        wake_up(&nv_workqueue_wait_queue);
+
+    return queued;
+}
+
+void NV_API_CALL nv_workqueue_complete(void)
+{
+    if (atomic_dec_and_test(&nv_workqueue_pending))
+        wake_up(&nv_workqueue_wait_queue);
+}
+
+void NV_API_CALL nv_workqueue_flush(void)
+{
+    wait_event(nv_workqueue_wait_queue,
+               atomic_read(&nv_workqueue_pending) == 0);
+
+    nv_workqueue_flush_private_queue();
+}
+
 static void os_execute_work_item(
     NV_TASKQUEUE_DATA_T *data
 )
@@ -1029,16 +1139,17 @@
     nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);
     nv_stack_t *sp = NULL;
 
-    NV_KMEM_CACHE_ALLOC_STACK(sp);
-    if (sp == NULL)
+    NV_KMEM_CACHE_ALLOC_STACK(sp);
+    if (sp != NULL)
     {
-        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
-        return;
+        rm_execute_work_item(sp, work->data);
+        NV_KMEM_CACHE_FREE_STACK(sp);
     }
-
-    rm_execute_work_item(sp, work->data);
+    else
+    {
+        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
+    }
 
     os_free_mem((void *)work);
-
-    NV_KMEM_CACHE_FREE_STACK(sp);
+    nv_workqueue_complete();
 }
@@ -1052,6 +1163,11 @@
     NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,
                       (void *)work);
-    NV_TASKQUEUE_SCHEDULE(&work->task);
+
+    if (!NV_TASKQUEUE_SCHEDULE(&work->task))
+    {
+        os_free_mem((void *)work);
+        return RM_ERR_NOT_READY;
+    }
 
     return RM_OK;
 }
--- /dev/null
+++ b/nv-workqueue.c
@@ -0,0 +1,63 @@
+// SPDX-License-Identifier: GPL-2.0-only
+/*
+ * Dedicated workqueue for the NVIDIA 340xx kernel module.
+ *
+ * This helper is GPL-licensed because workqueue allocation and destruction
+ * are GPL-only kernel APIs. The proprietary nvidia.ko module uses only the
+ * non-GPL exported queue and flush wrappers below.
+ */
+
+#include <linux/errno.h>
+#include <linux/export.h>
+#include <linux/init.h>
+#include <linux/module.h>
+#include <linux/version.h>
+#include <linux/workqueue.h>
+
+static struct workqueue_struct *nvidia_340xx_wq;
+
+int nvidia_340xx_wq_queue(struct work_struct *work);
+void nvidia_340xx_wq_flush(void);
+
+int nvidia_340xx_wq_queue(struct work_struct *work)
+{
+    return queue_work(nvidia_340xx_wq, work);
+}
+EXPORT_SYMBOL(nvidia_340xx_wq_queue);
+
+void nvidia_340xx_wq_flush(void)
+{
+    __flush_workqueue(nvidia_340xx_wq);
+}
+EXPORT_SYMBOL(nvidia_340xx_wq_flush);
+
+static int __init nvidia_340xx_wq_module_init(void)
+{
+#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 18, 0)
+    nvidia_340xx_wq = alloc_workqueue("nvidia-340xx", WQ_PERCPU, 0);
+#else
+    nvidia_340xx_wq = alloc_workqueue("nvidia-340xx", 0, 0);
+#endif
+
+    if (nvidia_340xx_wq == NULL)
+        return -ENOMEM;
+
+    return 0;
+}
+
+static void __exit nvidia_340xx_wq_module_exit(void)
+{
+    if (nvidia_340xx_wq != NULL)
+    {
+        drain_workqueue(nvidia_340xx_wq);
+        destroy_workqueue(nvidia_340xx_wq);
+        nvidia_340xx_wq = NULL;
+    }
+}
+
+module_init(nvidia_340xx_wq_module_init);
+module_exit(nvidia_340xx_wq_module_exit);
+
+MODULE_DESCRIPTION("Dedicated workqueue for NVIDIA 340xx");
+MODULE_LICENSE("GPL");
+
--- a/nv-gvi.c
+++ b/nv-gvi.c
@@ -29,7 +29,8 @@
     BOOL ret = TRUE;
 
     ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);
-    if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))
+    if (need_to_run_bottom_half &&
+        !(nv->flags & (NV_FLAG_GVI_IN_SUSPEND | NV_FLAG_GVI_STOPPING)))
     {
         NV_TASKQUEUE_SCHEDULE(&nvl->work.task);
     }
@@ -47,6 +48,8 @@
     nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);
     nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;
     nv  = NV_STATE_PTR(nvl);
 
-    rm_gvi_bh(nvl->isr_bh_sp, nv);
+    if (!(nv->flags & NV_FLAG_GVI_STOPPING))
+        rm_gvi_bh(nvl->isr_bh_sp, nv);
+    nv_workqueue_complete();
 }
@@ -80,14 +83,17 @@
     nv = NV_STATE_PTR(lnv);
 
-    status = rm_shutdown_gvi_device(sp, nv);
+    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;
+
+    synchronize_irq(nv->interrupt_line);
+    NV_TASKQUEUE_FLUSH();
+
+    status = rm_shutdown_gvi_device(sp, nv);
     if (status != 0)
     {
+        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;
         nv_printf(NV_DBG_ERRORS, "NVGVI: failed to stop gvi!\n");
         goto failed;
     }
-        
-    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;
-
-    NV_TASKQUEUE_FLUSH();
-
+    synchronize_irq(nv->interrupt_line);
+
     status = rm_gvi_suspend(sp, nv);
@@ -132,9 +138,11 @@
     }
 
     nv = NV_STATE_PTR(lnv);
+    /* rm_gvi_resume may re-enable GVI interrupts before it returns. */
+    nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;
     status = rm_gvi_resume(sp, nv);
-    if (status == RM_OK)
-        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;
+    if (status != RM_OK)
+        nv->flags |= NV_FLAG_GVI_IN_SUSPEND;
     NV_KMEM_CACHE_FREE_STACK(sp);
     return status;
 }
--- a/nv.c
+++ b/nv.c
@@ -772,7 +772,18 @@
         goto failed4;
     }
 
+    rc = nv_workqueue_init();
+    if (rc != 0)
+    {
+        nv_printf(NV_DBG_ERRORS,
+                  "NVRM: failed to initialize work tracking: %d\n", rc);
+        NV_KMEM_CACHE_FREE_STACK(sp);
+        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);
+        goto failed4;
+    }
+
     if (!rm_init_rm(sp))
     {
+        nv_workqueue_shutdown();
         NV_KMEM_CACHE_FREE_STACK(sp);
         NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);
@@ -816,5 +827,6 @@
     {
         rc = -ENODEV;
         nv_printf(NV_DBG_ERRORS, "NVRM: No NVIDIA graphics adapter found!\n");
+        nv_workqueue_shutdown();
         goto failed4;
     }
@@ -1050,4 +1062,5 @@
 failed5:
+    nv_workqueue_shutdown();
     rm_shutdown_rm(sp);
 
     NV_KMEM_CACHE_FREE_STACK(sp);
@@ -1107,4 +1120,5 @@
     // Shutdown the resource manager
+    nv_workqueue_shutdown();
     rm_shutdown_rm(sp);
 
 #if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \
@@ -1407,11 +1421,12 @@
         if (NV_IS_GVI_DEVICE(nv))
         {
+            nvl->work.data = (void *)nvl;
+            NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,
+                              (void *)&nvl->work);
+            nv->flags &= ~NV_FLAG_GVI_STOPPING;
             rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,
                              IRQF_SHARED, NV_DEV_NAME, (void *)nvl);
             if (rc == 0)
             {
-                nvl->work.data = (void *)nvl;
-                NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,
-                                  (void *)&nvl->work);
                 rm_init_gvi_device(sp, nv);
                 goto done;
@@ -1567,6 +1582,9 @@
         if (NV_IS_GVI_DEVICE(nv))
         {
-            rm_shutdown_gvi_device(sp, nv);
+            nv->flags |= NV_FLAG_GVI_STOPPING;
+            synchronize_irq(nv->interrupt_line);
             NV_TASKQUEUE_FLUSH();
+            rm_shutdown_gvi_device(sp, nv);
+            synchronize_irq(nv->interrupt_line);
             free_irq(nv->interrupt_line, (void *)nvl);
         }
@@ -3010,5 +3028,17 @@
         {
             rm_disable_gpu_state_persistence(sp, nv);
         }
-        NV_SHUTDOWN_ADAPTER(sp, nv, nvl);
+        if (NV_IS_GVI_DEVICE(nv))
+        {
+            nv->flags |= NV_FLAG_GVI_STOPPING;
+            synchronize_irq(nv->interrupt_line);
+            NV_TASKQUEUE_FLUSH();
+            rm_shutdown_gvi_device(sp, nv);
+            synchronize_irq(nv->interrupt_line);
+            free_irq(nv->interrupt_line, (void *)nvl);
+        }
+        else
+        {
+            NV_SHUTDOWN_ADAPTER(sp, nv, nvl);
+        }
         NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);

````

## Original Target File(s)

### File: `nv-linux.h`

````h
/* _NVRM_COPYRIGHT_BEGIN_
 *
 * Copyright 2001-2014 by NVIDIA Corporation.  All rights reserved.  All
 * information contained herein is proprietary and confidential to NVIDIA
 * Corporation.  Any use, reproduction, or disclosure without the written
 * permission of NVIDIA Corporation is prohibited.
 *
 * _NVRM_COPYRIGHT_END_
 */

#ifndef _NV_LINUX_H_
#define _NV_LINUX_H_

#include "nv.h"
#include "conftest.h"

#if !defined(NV_VMWARE)
#define NV_KERNEL_NAME "Linux"
#else
#include "nv-vmware.h"
#endif

#if defined(HAVE_NV_ANDROID)
#include <nv-android.h>
#endif

#ifndef AUTOCONF_INCLUDED
#if defined(NV_GENERATED_AUTOCONF_H_PRESENT)
#include <generated/autoconf.h>
#else
#include <linux/autoconf.h>
#endif
#endif

#if defined(NV_GENERATED_UTSRELEASE_H_PRESENT)
  #include <generated/utsrelease.h>
#endif

#if defined(NV_GENERATED_COMPILE_H_PRESENT)
  #include <generated/compile.h>
#endif

#include <linux/version.h>
#include <linux/utsname.h>

#if defined(NVCPU_ARM) && LINUX_VERSION_CODE < KERNEL_VERSION(3,17,0)
#undef CONFIG_XEN
#undef CONFIG_XEN_DOM0
#endif

#if LINUX_VERSION_CODE < KERNEL_VERSION(2, 6, 9)
#error "This driver does not support kernels older than 2.6.9!"
#elif LINUX_VERSION_CODE < KERNEL_VERSION(2, 7, 0)
#  define KERNEL_2_6
#elif LINUX_VERSION_CODE >= KERNEL_VERSION(3, 0, 0)
#  define KERNEL_3
#else
#error "This driver does not support development kernels!"
#endif

#if defined (CONFIG_SMP) && !defined (__SMP__)
#define __SMP__
#endif

#if defined (CONFIG_MODVERSIONS) && !defined (MODVERSIONS)
#  define MODVERSIONS
#endif

#include <linux/kernel.h>
#include <linux/module.h>
#include <linux/kmod.h>

#include <linux/mm.h>

#if !defined(VM_RESERVED)
#define VM_RESERVED    0x00000000
#endif
#if !defined(VM_DONTEXPAND)
#define VM_DONTEXPAND  0x00000000
#endif
#if !defined(VM_DONTDUMP)
#define VM_DONTDUMP    0x00000000
#endif

#include <linux/init.h>             /* module_init, module_exit         */
#include <linux/types.h>            /* pic_t, size_t, __u32, etc        */
#include <linux/errno.h>            /* error codes                      */
#include <linux/list.h>             /* circular linked list             */
#include <linux/stddef.h>           /* NULL, offsetof                   */
#include <linux/wait.h>             /* wait queues                      */
#include <linux/string.h>           /* strchr(), strpbrk()              */

#if !defined(NV_VMWARE)
#include <linux/ctype.h>            /* isspace(), etc                   */
#include <linux/console.h>          /* acquire_console_sem(), etc       */
#include <linux/cpufreq.h>          /* cpufreq_get                      */
#endif

#include <linux/slab.h>             /* kmalloc, kfree, etc              */
#include <linux/vmalloc.h>          /* vmalloc, vfree, etc              */

#include <linux/poll.h>             /* poll_wait                        */
#include <linux/delay.h>            /* mdelay, udelay                   */

#include <linux/sched.h>            /* suser(), capable() replacement   */

/*
 * sched.h was refactored with this commit (as part of Linux 4.11)
 *   2017-03-03  1827adb11ad26b2290dc9fe2aaf54976b2439865
 */
#if defined(NV_LINUX_SCHED_SIGNAL_H_PRESENT)
#include <linux/sched/signal.h>     /* task_lock(), task_unlock()       */
#endif

#if defined(NV_LINUX_SCHED_TASK_H_PRESENT)
#include <linux/sched/task.h>       /* task_lock(), task_unlock()       */
#endif

/* task and signal-related items, for kernels < 4.11: */
#include <linux/sched.h>            /* task_lock(), task_unlock()       */

#include <linux/moduleparam.h>      /* module_param()                   */
#if !defined(NV_VMWARE)
#include <asm/tlbflush.h>           /* flush_tlb(), flush_tlb_all()     */
#include <linux/cpu.h>              /* CPU hotplug support              */
#endif

#include <linux/pci.h>              /* pci_find_class, etc              */
#include <linux/interrupt.h>        /* tasklets, interrupt helpers      */
#include <linux/timer.h>

#include <asm/div64.h>              /* do_div()                         */
#if defined(NV_ASM_SYSTEM_H_PRESENT)
#include <asm/system.h>             /* cli, sli, save_flags             */
#endif
#include <asm/io.h>                 /* ioremap, virt_to_phys            */
#include <asm/uaccess.h>            /* access_ok                        */
#include <asm/page.h>               /* PAGE_OFFSET                      */
#include <asm/pgtable.h>            /* pte bit definitions              */

#if !defined(NV_FILE_OPERATIONS_HAS_IOCTL) && \
  !defined(NV_FILE_OPERATIONS_HAS_UNLOCKED_IOCTL)
#error "struct file_operations compile test likely failed!"
#endif

#if defined(CONFIG_VGA_ARB)
#include <linux/vgaarb.h>
#endif

#if defined(NV_VM_INSERT_PAGE_PRESENT)
#include <linux/pagemap.h>
#include <linux/dma-mapping.h>
#endif

#if defined(NV_SCATTERLIST_HAS_PAGE_LINK)
#include <linux/scatterlist.h>
#endif

#include <linux/spinlock.h>
#if defined(NV_LINUX_SEMAPHORE_H_PRESENT)
#include <linux/semaphore.h>
#else
#include <asm/semaphore.h>
#endif
#include <linux/completion.h>
#include <linux/highmem.h>

#include <linux/workqueue.h>        /* workqueue                        */

#if !defined(NV_VMWARE)
#if defined(NV_LINUX_EFI_H_PRESENT)
#include <linux/efi.h>              /* efi_enabled                      */
#endif
#if defined(NV_LINUX_SCREEN_INFO_H_PRESENT)
#include <linux/screen_info.h>      /* screen_info                      */
#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 20, 0)
#include <linux/sysfb.h>            /* sysfb_primary_display            */
#endif
#else
#include <linux/tty.h>              /* screen_info                      */
#endif
#endif

#if !defined(CONFIG_PCI)
#warning "Attempting to build driver for a platform with no PCI support!"
#include <asm-generic/pci-dma-compat.h>
#endif

#if defined(NV_EFI_ENABLED_PRESENT) && defined(NV_EFI_ENABLED_ARGUMENT_COUNT)
#if (NV_EFI_ENABLED_ARGUMENT_COUNT == 1)
#define NV_EFI_ENABLED() efi_enabled(EFI_BOOT)
#else
#error "NV_EFI_ENABLED_ARGUMENT_COUNT value unrecognized!"
#endif
#elif !defined(NV_VMWARE) && \
  (defined(NV_EFI_ENABLED_PRESENT) || defined(efi_enabled))
#define NV_EFI_ENABLED() efi_enabled
#else
#define NV_EFI_ENABLED() 0
#endif

#if defined(CONFIG_CRAY_XT)
#include <cray/cray_nvidia.h>
RM_STATUS nvos_forward_error_to_cray(struct pci_dev *, NvU32,
        const char *, va_list);
#endif

#if defined(NV_ASM_SET_MEMORY_H_PRESENT)
#include <asm/set_memory.h>
#endif

#if defined(NV_SET_MEMORY_UC_PRESENT)
#undef NV_SET_PAGES_UC_PRESENT
#undef NV_CHANGE_PAGE_ATTR_PRESENT
#elif defined(NV_SET_PAGES_UC_PRESENT)
#undef NV_CHANGE_PAGE_ATTR_PRESENT
#endif

#if !defined(NV_VMWARE) && !defined(NVCPU_FAMILY_ARM) && !defined(NVCPU_PPC64LE)
#if !defined(NV_SET_MEMORY_UC_PRESENT) && !defined(NV_SET_PAGES_UC_PRESENT) && \
  !defined(NV_CHANGE_PAGE_ATTR_PRESENT)
#error "This driver requires the ability to change memory types!"
#endif
#endif

/*
 * Using change_page_attr() on early Linux/x86-64 2.6 kernels may
 * result in a BUG() being triggered. The underlying problem
 * actually exists on multiple architectures and kernels, but only
 * the above check for the condition and trigger a BUG().
 *
 * Note that this is a due to a bug in the Linux kernel, not an
 * NVIDIA driver bug.
 *
 * We therefore need to determine at runtime if change_page_attr()
 * can be used safely on these kernels.
 */
#if !defined(NV_VMWARE) && \
  defined(NV_CHANGE_PAGE_ATTR_PRESENT) && defined(NVCPU_X86_64) && \
  (LINUX_VERSION_CODE < KERNEL_VERSION(2, 6, 11))
#define NV_CHANGE_PAGE_ATTR_BUG_PRESENT
#endif

/*
 * Traditionally, CONFIG_XEN indicated that the target kernel was
 * built exclusively for use under a Xen hypervisor, requiring
 * modifications to or disabling of a variety of NVIDIA graphics
 * driver code paths. As of the introduction of CONFIG_PARAVIRT
 * and support for Xen hypervisors within the CONFIG_PARAVIRT_GUEST
 * architecture, CONFIG_XEN merely indicates that the target
 * kernel can run under a Xen hypervisor, but not that it will.
 *
 * If CONFIG_XEN and CONFIG_PARAVIRT are defined, the old Xen
 * specific code paths are disabled. If the target kernel executes
 * stand-alone, the NVIDIA graphics driver will work fine. If the
 * kernels executes under a Xen (or other) hypervisor, however, the
 * NVIDIA graphics driver has no way of knowing and is unlikely
 * to work correctly.
 */
#if defined(CONFIG_XEN) && !defined(CONFIG_PARAVIRT) && !defined(NVCPU_ARM)
#include <asm/maddr.h>
#include <xen/interface/memory.h>
#define NV_XEN_SUPPORT_FULLY_VIRTUALIZED_KERNEL
#endif

#ifdef CONFIG_PROC_FS
#include <linux/proc_fs.h>
#include <linux/seq_file.h>
#endif

#ifdef CONFIG_KDB
#include <linux/kdb.h>
#include <asm/kdb.h>
#endif

#if defined(CONFIG_X86_REMOTE_DEBUG)
#include <linux/gdb.h>
#endif

#if defined(DEBUG) && defined(CONFIG_KGDB) && \
    defined(NVCPU_FAMILY_ARM)
#include <asm/kgdb.h>
#endif

#if (defined(NVCPU_X86) || defined(NVCPU_X86_64)) && \
  !defined(NV_XEN_SUPPORT_FULLY_VIRTUALIZED_KERNEL)
#define NV_ENABLE_PAT_SUPPORT
#endif

#define NV_PAT_MODE_DISABLED    0
#define NV_PAT_MODE_KERNEL      1
#define NV_PAT_MODE_BUILTIN     2

extern int nv_pat_mode;

#if !defined(NV_VMWARE) && defined(CONFIG_HOTPLUG_CPU)
#define NV_ENABLE_HOTPLUG_CPU
#include <linux/notifier.h>         /* struct notifier_block, etc       */
#endif

#if !defined(NV_VMWARE) && \
  (defined(CONFIG_I2C) || defined(CONFIG_I2C_MODULE))
#include <linux/i2c.h>
#endif

#if !defined(NV_VMWARE) && defined(CONFIG_ACPI)
#include <linux/acpi.h>
#if defined(NV_ACPI_DEVICE_OPS_HAS_MATCH) || defined(ACPI_VIDEO_HID)
#define NV_LINUX_ACPI_EVENTS_SUPPORTED 1
#endif
#endif

#if defined(NV_PCI_DMA_MAPPING_ERROR_PRESENT)
#if (NV_PCI_DMA_MAPPING_ERROR_ARGUMENT_COUNT == 2)
#define NV_PCI_DMA_MAPPING_ERROR(dev, addr) \
    pci_dma_mapping_error(dev, addr)
#elif (NV_PCI_DMA_MAPPING_ERROR_ARGUMENT_COUNT == 1)
#define NV_PCI_DMA_MAPPING_ERROR(dev, addr) \
    pci_dma_mapping_error(addr)
#else
#error "NV_PCI_DMA_MAPPING_ERROR_ARGUMENT_COUNT value unrecognized!"
#endif
#elif defined(NV_VM_INSERT_PAGE_PRESENT)
#error "NV_PCI_DMA_MAPPING_ERROR() undefined!"
#endif

#if defined(NV_LINUX_ACPI_EVENTS_SUPPORTED)
#if (NV_ACPI_WALK_NAMESPACE_ARGUMENT_COUNT == 6)
#define NV_ACPI_WALK_NAMESPACE(type, args...) acpi_walk_namespace(type, args)
#elif (NV_ACPI_WALK_NAMESPACE_ARGUMENT_COUNT == 7)
#define NV_ACPI_WALK_NAMESPACE(type, start_object, max_depth, \
        user_function, args...) \
    acpi_walk_namespace(type, start_object, max_depth, \
            user_function, NULL, args)
#else
#error "NV_ACPI_WALK_NAMESPACE_ARGUMENT_COUNT value unrecognized!"
#endif
#endif

#if defined(CONFIG_PREEMPT_RT) || defined(CONFIG_PREEMPT_RT_FULL)
#define NV_CONFIG_PREEMPT_RT 1
#endif

typedef spinlock_t                nv_spinlock_t;
#define NV_SPIN_LOCK_INIT(lock)   spin_lock_init(lock)
#define NV_SPIN_LOCK_IRQ(lock)    spin_lock_irq(lock)
#define NV_SPIN_UNLOCK_IRQ(lock)  spin_unlock_irq(lock)
#define NV_SPIN_LOCK_IRQSAVE(lock,flags) spin_lock_irqsave(lock,flags)
#define NV_SPIN_UNLOCK_IRQRESTORE(lock,flags) spin_unlock_irqrestore(lock,flags)
#define NV_SPIN_LOCK(lock)        spin_lock(lock)
#define NV_SPIN_UNLOCK(lock)      spin_unlock(lock)
#define NV_SPIN_UNLOCK_WAIT(lock) spin_unlock_wait(lock)

#if defined(NVCPU_X86)
#ifndef write_cr4
#define write_cr4(x) __asm__ ("movl %0,%%cr4" :: "r" (x));
#endif

#ifndef read_cr4
#define read_cr4()                                  \
 ({                                                 \
      unsigned int __cr4;                           \
      __asm__ ("movl %%cr4,%0" : "=r" (__cr4));     \
      __cr4;                                        \
  })
#endif

#ifndef wbinvd
#define wbinvd() __asm__ __volatile__("wbinvd" ::: "memory");
#endif
#endif /* defined(NVCPU_X86) */

#if defined(NV_WRITE_CR4_PRESENT)
#define NV_READ_CR4()       read_cr4()
#define NV_WRITE_CR4(cr4)   write_cr4(cr4)
#else
#define NV_READ_CR4()       __read_cr4()
#define NV_WRITE_CR4(cr4)   __write_cr4(cr4)
#endif

#ifndef get_cpu
#define get_cpu() smp_processor_id()
#define put_cpu()
#endif

#if !defined(unregister_hotcpu_notifier)
#define unregister_hotcpu_notifier unregister_cpu_notifier
#endif
#if !defined(register_hotcpu_notifier)
#define register_hotcpu_notifier register_cpu_notifier
#endif

#if !defined (list_for_each)
#define list_for_each(pos, head) \
        for (pos = (head)->next; pos != (head); pos = (pos)->next)
#endif

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
#if !defined(pmd_large)
#define pmd_large(_pmd) \
    ((pmd_val(_pmd) & (_PAGE_PSE|_PAGE_PRESENT)) == (_PAGE_PSE|_PAGE_PRESENT))
#endif
#endif /* defined(NVCPU_X86) || defined(NVCPU_X86_64) */

#if !defined(NV_VMWARE)
#define NV_GET_PAGE_COUNT(page_ptr) \
  ((unsigned int)page_count(NV_GET_PAGE_STRUCT(page_ptr->phys_addr)))
#define NV_GET_PAGE_FLAGS(page_ptr) \
  (NV_GET_PAGE_STRUCT(page_ptr->phys_addr)->flags)
#define NV_LOCK_PAGE(ptr_ptr) \
  SetPageReserved(NV_GET_PAGE_STRUCT(page_ptr->phys_addr))
#define NV_UNLOCK_PAGE(page_ptr) \
  ClearPageReserved(NV_GET_PAGE_STRUCT(page_ptr->phys_addr))
#endif

#if !defined(__GFP_COMP)
#define __GFP_COMP 0
#endif

#if !defined(DEBUG) && defined(__GFP_NOWARN)
#define NV_GFP_KERNEL (GFP_KERNEL | __GFP_NOWARN)
#define NV_GFP_ATOMIC (GFP_ATOMIC | __GFP_NOWARN)
#else
#define NV_GFP_KERNEL (GFP_KERNEL)
#define NV_GFP_ATOMIC (GFP_ATOMIC)
#endif

#if defined(GFP_DMA32)
/*
 * GFP_DMA32 is similar to GFP_DMA, but instructs the Linux zone
 * allocator to allocate memory from the first 4GB on platforms
 * such as Linux/x86-64; the alternative is to use an IOMMU such
 * as the one implemented with the K8 GART, if available.
 */
#define NV_GFP_DMA32 (NV_GFP_KERNEL | GFP_DMA32)
#else
#define NV_GFP_DMA32 (NV_GFP_KERNEL)
#endif

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
#define CACHE_FLUSH()  asm volatile("wbinvd":::"memory")
#define WRITE_COMBINE_FLUSH() asm volatile("sfence":::"memory")
#elif defined(NVCPU_FAMILY_ARM)
#if defined(NVCPU_ARM)
    static inline void nv_flush_cache_cpu(void *info)
    {
        __cpuc_flush_kern_all();
    }
#define CACHE_FLUSH()            nv_flush_cache_cpu(NULL)
#define CACHE_FLUSH_ALL()        NV_ON_EACH_CPU(nv_flush_cache_cpu, NULL, 1)
#if defined(NV_OUTER_FLUSH_ALL_PRESENT)
#define OUTER_FLUSH_ALL()               outer_flush_all()
#endif
#if defined(CONFIG_OUTER_CACHE)
#define OUTER_FLUSH_RANGE(start, end)   outer_flush_range((start),(end))
#endif
#if LINUX_VERSION_CODE < KERNEL_VERSION(4,3,0)
#define WRITE_COMBINE_FLUSH()    { dsb(); outer_sync(); }
#elif defined(CONFIG_ARM_HEAVY_MB)
#define WRITE_COMBINE_FLUSH()    { dsb(); arm_heavy_mb(); }
#else
#define WRITE_COMBINE_FLUSH()    { dsb(); }
#endif
#elif defined(NVCPU_AARCH64)
    static inline void nv_flush_cache_cpu(void *info)
    {
        flush_cache_all();
    }
#define CACHE_FLUSH()            nv_flush_cache_cpu(NULL)
#define CACHE_FLUSH_ALL()        NV_ON_EACH_CPU(nv_flush_cache_cpu, NULL, 1)
#define WRITE_COMBINE_FLUSH()    mb()
#endif
#elif defined(NVCPU_PPC64LE)
#define CACHE_FLUSH()            asm volatile("sync":::"memory")
#define WRITE_COMBINE_FLUSH()    asm volatile("sync":::"memory")
#endif

#if !defined(IRQF_SHARED)
#define IRQF_SHARED SA_SHIRQ
#endif

#define NV_MAX_RECURRING_WARNING_MESSAGES 10

#if (defined(CONFIG_DMAR) || defined(CONFIG_INTEL_IOMMU))
#define NV_INTEL_IOMMU 1
#endif

/* add support for iommu.
 * On the x86-64 platform, the driver may need to remap system
 * memory pages via AMD K8/Intel VT-d IOMMUs if a given
 * GPUs addressing capabilities are limited such that it can
 * not access the original page directly. Examples of this
 * are legacy PCI-E devices.
 */
#if (defined(NVCPU_X86_64) && !defined(GFP_DMA32)) || \
   defined(NV_INTEL_IOMMU) || defined(NV_XEN_SUPPORT_FULLY_VIRTUALIZED_KERNEL) || \
   defined(NVCPU_PPC64LE)
#define NV_SG_MAP_BUFFERS 1
#endif

/*
 * Limit use of IOMMU space to 60 MB, leaving 4 MB for the rest
 * of the system (assuming a 64 MB IOMMU aperture).
 * This is not required if Intel VT-d IOMMU is used to remap pages.
 */
#if !defined(NV_INTEL_IOMMU) && !defined(NVCPU_PPC64LE)
#define NV_NEED_REMAP_CHECK 1
#define NV_REMAP_LIMIT_DEFAULT  (60 * 1024 * 1024)
#endif

#if defined(NV_SG_INIT_TABLE_PRESENT)
#define NV_SG_INIT_TABLE(sgl, nents) \
    sg_init_table(sgl, nents)
#else
#define NV_SG_INIT_TABLE(sgl, nents) \
    memset(sgl, 0, (sizeof(*(sgl)) * (nents)));
#endif

#ifndef NVWATCH

/* various memory tracking/debugging techniques
 * disabled for retail builds, enabled for debug builds
 */

// allow an easy way to convert all debug printfs related to memory
// management back and forth between 'info' and 'errors'
#if defined(NV_DBG_MEM)
#define NV_DBG_MEMINFO NV_DBG_ERRORS
#else
#define NV_DBG_MEMINFO NV_DBG_INFO
#endif

#if defined(NV_MEM_LOGGER)
#ifndef NV_ENABLE_MEM_TRACKING
#define NV_ENABLE_MEM_TRACKING 1
#endif
#endif

#define NV_MEM_TRACKING_PAD_SIZE(size) \
    (size) = NV_ALIGN_UP((size + sizeof(void *)), sizeof(void *))

#define NV_MEM_TRACKING_HIDE_SIZE(ptr, size)            \
    if ((ptr != NULL) && (*(ptr) != NULL))              \
    {                                                   \
        NvU8 *__ptr;                                    \
        *(unsigned long *) *(ptr) = (size);             \
        __ptr = *(ptr); __ptr += sizeof(void *);        \
        *(ptr) = (void *) __ptr;                        \
    }
#define NV_MEM_TRACKING_RETRIEVE_SIZE(ptr, size)        \
    {                                                   \
        NvU8 *__ptr = (ptr); __ptr -= sizeof(void *);   \
        (ptr) = (void *) __ptr;                         \
        (size) = *(unsigned long *) (ptr);              \
    }

/* poor man's memory allocation tracker.
 * main intention is just to see how much memory is being used to recognize
 * when memory usage gets out of control or if memory leaks are happening
 */

/* keep track of memory usage */
#if defined(NV_ENABLE_MEM_TRACKING)

/* print out a running tally of memory allocation amounts, disabled by default */
// #define POOR_MANS_MEM_CHECK 1


/* slightly more advanced memory allocation tracker.
 * track who's allocating memory and print out a list of currently allocated
 * memory at key points in the driver
 */

#define MEMDBG_ALLOC(a,b) (a = kmalloc(b, NV_GFP_ATOMIC))
#define MEMDBG_FREE(a)    (kfree(a))

#include "nv-memdbg.h"

#undef MEMDBG_ALLOC
#undef MEMDBG_FREE

/* print out list of memory allocations */
/* default to enabled for now */
#define LIST_MEM_CHECK 1

/* decide which memory types to apply mem trackers to */
#define VM_CHECKER 1
#define KM_CHECKER 1

#endif  /* NV_ENABLE_MEM_TRACKING */

#if defined(VM_CHECKER)
/* kernel virtual memory usage/allocation information */
extern NvU32 vm_usage;
extern struct mem_track_t *vm_list;
extern nv_spinlock_t vm_lock;

#  if defined(POOR_MANS_MEM_CHECK)
#    define VM_PRINT(str, args...)   printk(str, ##args)
#  else
#    define VM_PRINT(str, args...)
#  endif
#  if defined(LIST_MEM_CHECK)
#    define VM_ADD_MEM(a,b,c,d)      nv_add_mem(&vm_list, a, b, c, d)
#    define VM_FREE_MEM(a,b,c,d)     nv_free_mem(&vm_list, a, b, c, d)
#  else
#    define VM_ADD_MEM(a,b,c,d)
#    define VM_FREE_MEM(a,b,c,d)
#  endif
#  define VM_ALLOC_RECORD(ptr, size, name)                                   \
        if (ptr != NULL)                                                     \
        {                                                                    \
            NV_SPIN_LOCK(&vm_lock);                                          \
            vm_usage += size;                                                \
            VM_PRINT("NVRM: %s (0x%p: 0x%x): VM usage is now 0x%x bytes\n",  \
                name, (void *)ptr, size, vm_usage);                          \
            VM_ADD_MEM(ptr, size, __FILE__, __LINE__);                       \
            NV_SPIN_UNLOCK(&vm_lock);                                        \
        }
#  define VM_FREE_RECORD(ptr, size, name)                                    \
        if (ptr != NULL)                                                     \
        {                                                                    \
            NV_SPIN_LOCK(&vm_lock);                                          \
            vm_usage -= size;                                                \
            VM_PRINT("NVRM: %s (0x%p: 0x%x): VM usage is now 0x%x bytes\n",  \
                name, (void *)ptr, size, vm_usage);                          \
            VM_FREE_MEM(ptr, size, __FILE__, __LINE__);                      \
            NV_SPIN_UNLOCK(&vm_lock);                                        \
        }
#else
#  define VM_ALLOC_RECORD(a,b,c)
#  define VM_FREE_RECORD(a,b,c)
#endif

#if defined(KM_CHECKER)
/* kernel logical memory usage/allocation information */
extern NvU32 km_usage;
extern struct mem_track_t *km_list;
extern nv_spinlock_t km_lock;

#  if defined(POOR_MANS_MEM_CHECK)
#    define KM_PRINT(str, args...)   printk(str, ##args)
#  else
#    define KM_PRINT(str, args...)
#  endif
#  if defined(LIST_MEM_CHECK)
#    define KM_ADD_MEM(a,b,c,d)      nv_add_mem(&km_list, a, b, c, d)
#    define KM_FREE_MEM(a,b,c,d)     nv_free_mem(&km_list, a, b, c, d)
#  else
#    define KM_ADD_MEM(a,b,c,d)
#    define KM_FREE_MEM(a,b,c,d)
#  endif
#  define KM_ALLOC_RECORD(ptr, size, name)                                   \
        if (ptr != NULL)                                                     \
        {                                                                    \
            unsigned long __eflags;                                          \
            NV_SPIN_LOCK_IRQSAVE(&km_lock, __eflags);                        \
            km_usage += size;                                                \
            KM_PRINT("NVRM: %s (0x%p: 0x%x): KM usage is now 0x%x bytes\n",  \
                name, (void *)ptr, size, km_usage);                          \
            KM_ADD_MEM(ptr, size, __FILE__, __LINE__);                       \
            NV_SPIN_UNLOCK_IRQRESTORE(&km_lock, __eflags);                   \
        }
#  define KM_FREE_RECORD(ptr, size, name)                                    \
        if (ptr != NULL)                                                     \
        {                                                                    \
            unsigned long __eflags;                                          \
            NV_SPIN_LOCK_IRQSAVE(&km_lock, __eflags);                        \
            km_usage -= size;                                                \
            KM_PRINT("NVRM: %s (0x%p: 0x%x): KM usage is now 0x%x bytes\n",  \
                name, (void *)ptr, size, km_usage);                          \
            KM_FREE_MEM(ptr, size, __FILE__, __LINE__);                      \
            NV_SPIN_UNLOCK_IRQRESTORE(&km_lock, __eflags);                   \
        }
#else
#  define KM_ALLOC_RECORD(a,b,c)
#  define KM_FREE_RECORD(a,b,c)
#endif

#if defined(NV_VMALLOC_HAS_PGPROT_T_ARG)
#define NV_VMALLOC(ptr, size)                               \
    {                                                       \
        (ptr) = __vmalloc(size, GFP_KERNEL, PAGE_KERNEL);   \
        VM_ALLOC_RECORD(ptr, size, "vm_vmalloc");           \
    }
#else
#define NV_VMALLOC(ptr, size)                               \
    {                                                       \
        (ptr) = __vmalloc(size, GFP_KERNEL);   \
        VM_ALLOC_RECORD(ptr, size, "vm_vmalloc");           \
    }
#endif

#define NV_VFREE(ptr, size)                         \
    {                                               \
        VM_FREE_RECORD(ptr, size, "vm_vfree");      \
        vfree((void *) (ptr));                      \
    }

#if !defined(NV_VMWARE)
#define NV_IOREMAP(ptr, physaddr, size) \
    { \
        (ptr) = ioremap(physaddr, size); \
        VM_ALLOC_RECORD(ptr, size, "vm_ioremap"); \
    }

#define NV_IOREMAP_NOCACHE NV_IOREMAP

#if defined(NV_IOREMAP_CACHE_PRESENT)
#define NV_IOREMAP_CACHE(ptr, physaddr, size)            \
    {                                                    \
        (ptr) = ioremap_cache(physaddr, size);           \
        VM_ALLOC_RECORD(ptr, size, "vm_ioremap_cache");  \
    }
#else
#define NV_IOREMAP_CACHE NV_IOREMAP
#endif

#if defined(NV_IOREMAP_WC_PRESENT)
#define NV_IOREMAP_WC(ptr, physaddr, size)            \
    {                                                 \
        (ptr) = ioremap_wc(physaddr, size);           \
        VM_ALLOC_RECORD(ptr, size, "vm_ioremap_wc");  \
    }
#else
#define NV_IOREMAP_WC NV_IOREMAP_NOCACHE
#endif

#define NV_IOUNMAP(ptr, size) \
    { \
        VM_FREE_RECORD(ptr, size, "vm_iounmap"); \
        iounmap(ptr); \
    }

#define NV_KMALLOC(ptr, size) \
    { \
        (ptr) = kmalloc(size, NV_GFP_KERNEL); \
        KM_ALLOC_RECORD(ptr, size, "km_alloc"); \
    }

#define NV_KMALLOC_ATOMIC(ptr, size) \
    { \
        (ptr) = kmalloc(size, NV_GFP_ATOMIC); \
        KM_ALLOC_RECORD(ptr, size, "km_alloc_atomic"); \
    }


#define NV_KFREE(ptr, size) \
    { \
        KM_FREE_RECORD(ptr, size, "km_free"); \
        kfree((void *) (ptr)); \
    }

#define NV_GET_FREE_PAGES(ptr, order, gfp_mask)      \
    {                                                \
        (ptr) = __get_free_pages(gfp_mask, order);   \
    }

#define NV_FREE_PAGES(ptr, order)                    \
    {                                                \
        free_pages(ptr, order);                      \
    }

#if defined(NV_KMEM_CACHE_CREATE_PRESENT)
#if (NV_KMEM_CACHE_CREATE_ARGUMENT_COUNT == 6)
#define NV_KMEM_CACHE_CREATE(kmem_cache, name, type)            \
    {                                                           \
        kmem_cache = kmem_cache_create(name, sizeof(type),      \
                        0, 0, NULL, NULL);                      \
    }
#elif (NV_KMEM_CACHE_CREATE_ARGUMENT_COUNT == 5)
#if LINUX_VERSION_CODE >= KERNEL_VERSION(4, 16, 0)
#define NV_KMEM_CACHE_CREATE(kmem_cache, name, type)            \
    {                                                           \
        kmem_cache = kmem_cache_create_usercopy(name, sizeof(type), 0, 0, 0, sizeof(type), NULL); \
    }
#else
#define NV_KMEM_CACHE_CREATE(kmem_cache, name, type)            \
    {                                                           \
        kmem_cache = kmem_cache_create(name, sizeof(type),      \
                        0, 0, NULL);                            \
    }
#endif
#else
#error "NV_KMEM_CACHE_CREATE_ARGUMENT_COUNT value unrecognized!"
#endif
#define NV_KMEM_CACHE_DESTROY(kmem_cache)                       \
    {                                                           \
        kmem_cache_destroy(kmem_cache);                         \
        kmem_cache = NULL;                                      \
    }
#else
#error "NV_KMEM_CACHE_CREATE() undefined (kmem_cache_create() unavailable)!"
#endif

#define NV_KMEM_CACHE_ALLOC(ptr, kmem_cache, type)              \
    {                                                           \
        (ptr) = kmem_cache_alloc(kmem_cache, GFP_KERNEL);       \
    }

#define NV_KMEM_CACHE_FREE(ptr, type, kmem_cache)               \
    {                                                           \
        kmem_cache_free(kmem_cache, ptr);                       \
    }
#endif

extern void *nvidia_p2p_page_t_cache;
extern void *nv_stack_t_cache;

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
#define NV_KMEM_CACHE_ALLOC_STACK(ptr)                                  \
    {                                                                   \
        NV_KMEM_CACHE_ALLOC(ptr, nv_stack_t_cache, nv_stack_t);         \
        if ((ptr) != NULL)                                              \
        {                                                               \
            (ptr)->size = sizeof((ptr)->stack);                         \
            (ptr)->top = (ptr)->stack + (ptr)->size;                    \
        }                                                               \
    }

#define NV_KMEM_CACHE_FREE_STACK(ptr)                                   \
    {                                                                   \
        NV_KMEM_CACHE_FREE((ptr), nv_stack_t, nv_stack_t_cache);        \
        (ptr) = NULL;                                                   \
    }
#else
#define NV_KMEM_CACHE_ALLOC_STACK(ptr) (ptr) = ((void *)(NvUPtr)-1)
#define NV_KMEM_CACHE_FREE_STACK(ptr) (void)ptr
#endif

#if defined(NV_VMAP_PRESENT)
#if (NV_VMAP_ARGUMENT_COUNT == 2)
#define NV_VMAP_KERNEL(ptr, pages, count, prot)                         \
    {                                                                   \
        (ptr) = (unsigned long)vmap(pages, count);                      \
        VM_ALLOC_RECORD((void *)ptr, (count) * PAGE_SIZE, "vm_vmap");   \
    }
#elif (NV_VMAP_ARGUMENT_COUNT == 4)
#ifndef VM_MAP
#define VM_MAP  0
#endif
#define NV_VMAP_KERNEL(ptr, pages, count, prot)                         \
    {                                                                   \
        (ptr) = (unsigned long)vmap(pages, count, VM_MAP, prot);        \
        VM_ALLOC_RECORD((void *)ptr, (count) * PAGE_SIZE, "vm_vmap");   \
    }
#else
#error "NV_VMAP_ARGUMENT_COUNT value unrecognized!"
#endif
#else
#error "NV_VMAP() undefined (vmap() unavailable)!"
#endif

#define NV_VUNMAP_KERNEL(ptr, count)                                    \
    {                                                                   \
        VM_FREE_RECORD((void *)ptr, (count) * PAGE_SIZE, "vm_vunmap");  \
        vunmap((void *)(ptr));                                          \
    }

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
#define NV_VMAP(addr, pages, count, cached)                             \
    {                                                                   \
        pgprot_t __prot = (cached) ? PAGE_KERNEL : PAGE_KERNEL_NOCACHE; \
        void *__ptr = nv_vmap(pages, count, __prot);                    \
        (addr) = (unsigned long)__ptr;                                  \
    }
#elif defined(NVCPU_ARM)
#define NV_VMAP(addr, pages, count, cached)                             \
    {                                                                   \
        void *__ptr;                                                    \
        pgprot_t __prot = PAGE_KERNEL;                                  \
        if (!cached)                                                    \
            __prot = NV_PGPROT_UNCACHED(__prot);                        \
        __ptr = nv_vmap(pages, count, __prot);                          \
        (addr) = (unsigned long)__ptr;                                  \
    }
#elif defined(NVCPU_PPC64LE) || defined(NVCPU_AARCH64)
#define NV_VMAP(addr, pages, count, cached)                             \
    {                                                                   \
        /* All memory cached in PPC64LE; can't honor 'cached' input.
         * For now, treat all memory as cached on AArch64 as well. */   \
        void *__ptr = nv_vmap(pages, count, PAGE_KERNEL);               \
        (addr) = (unsigned long)__ptr;                                  \
    }
#endif

#define NV_VUNMAP(addr, count) nv_vunmap((void *)addr, count)

#endif /* !defined NVWATCH */

#if defined(NV_SMP_CALL_FUNCTION_PRESENT)
#if (NV_SMP_CALL_FUNCTION_ARGUMENT_COUNT == 4)
#define NV_SMP_CALL_FUNCTION(func, info, wait)               \
    do {                                                     \
        smp_call_function(func, info, 1, wait);              \
    } while(0)
#elif (NV_SMP_CALL_FUNCTION_ARGUMENT_COUNT == 3)
#define NV_SMP_CALL_FUNCTION(func, info, wait)               \
    do {                                                     \
        smp_call_function(func, info, wait);                 \
    } while(0)
#else
#error "NV_SMP_CALL_FUNCTION_ARGUMENT_COUNT value unrecognized!"
#endif
#elif defined(CONFIG_SMP)
#error "NV_SMP_CALL_FUNCTION() undefined (smp_call_function() unavailable)!"
#endif

#if defined(NV_ON_EACH_CPU_PRESENT)
#if (NV_ON_EACH_CPU_ARGUMENT_COUNT == 4)
#define NV_ON_EACH_CPU(func, info, wait)               \
    do {                                               \
        on_each_cpu(func, info, 1, wait);              \
     } while (0)
#elif (NV_ON_EACH_CPU_ARGUMENT_COUNT == 3)
#define NV_ON_EACH_CPU(func, info, wait)               \
    do {                                               \
        on_each_cpu(func, info, wait);                 \
     } while(0)
#else
#error "NV_ON_EACH_CPU_ARGUMENT_COUNT value unrecognized!"
#endif
#elif defined(CONFIG_SMP)
#error "NV_ON_EACH_CPU() undefined (on_each_cpu() unavailable)!"
#endif

static inline void nv_execute_on_all_cpus(void (*func)(void *info), void *info)
{
#if !defined(CONFIG_SMP)
    func(info);
#else
    NV_ON_EACH_CPU(func, info, 1);
#endif
}

#if defined(NV_CONFIG_PREEMPT_RT)
#define NV_INIT_MUTEX(mutex) sema_init(mutex,1)
#else
#if !defined(__SEMAPHORE_INITIALIZER) && defined(__COMPAT_SEMAPHORE_INITIALIZER)
#define __SEMAPHORE_INITIALIZER __COMPAT_SEMAPHORE_INITIALIZER
#endif
#define NV_INIT_MUTEX(mutex)                       \
    {                                              \
        struct semaphore __mutex =                 \
            __SEMAPHORE_INITIALIZER(*(mutex), 1);  \
        *(mutex) = __mutex;                        \
    }
#endif

#if !defined(NV_VMWARE)
#if defined(NV_GET_NUM_PHYSPAGES_PRESENT)
#define NV_NUM_PHYSPAGES                get_num_physpages()
#else
#define NV_NUM_PHYSPAGES                num_physpages
#endif
#define NV_GET_CURRENT_PROCESS()        current->tgid
#define NV_IN_ATOMIC()                  in_atomic()
#define NV_LOCAL_BH_DISABLE()           local_bh_disable()
#define NV_LOCAL_BH_ENABLE()            local_bh_enable()
#define NV_COPY_TO_USER(to, from, n)    copy_to_user(to, from, n)
#define NV_COPY_FROM_USER(to, from, n)  copy_from_user(to, from, n)
#endif

#define NV_IS_SUSER()                   capable(CAP_SYS_ADMIN)
#define NV_PCI_DEVICE_NAME(dev)         ((dev)->pretty_name)
#define NV_CLI()                        local_irq_disable()
#define NV_SAVE_FLAGS(eflags)           local_save_flags(eflags)
#define NV_RESTORE_FLAGS(eflags)        local_irq_restore(eflags)
#define NV_MAY_SLEEP()                  (!irqs_disabled() && !in_interrupt() && !NV_IN_ATOMIC())
#define NV_MODULE_PARAMETER(x)          module_param(x, int, 0)
#define NV_MODULE_STRING_PARAMETER(x)   module_param(x, charp, 0)
#undef  MODULE_PARM

#if !defined(NV_VMWARE)
#if defined(num_present_cpus)
#define NV_NUM_CPUS()                 num_present_cpus()
#else
#define NV_NUM_CPUS()                 num_online_cpus()
#endif
#endif

#if defined(NV_XEN_SUPPORT_FULLY_VIRTUALIZED_KERNEL)
#define NV_GET_DMA_ADDRESS(phys_addr) phys_to_machine(phys_addr)
#else
#define NV_GET_DMA_ADDRESS(phys_addr) (phys_addr)
#endif

#define NV_GET_PAGE_STRUCT(phys_page) virt_to_page(__va(phys_page))
#define NV_VMA_PGOFF(vma)             ((vma)->vm_pgoff)
#define NV_VMA_SIZE(vma)              ((vma)->vm_end - (vma)->vm_start)
#define NV_VMA_OFFSET(vma)            (((NvU64)(vma)->vm_pgoff) << PAGE_SHIFT)
#define NV_VMA_PRIVATE(vma)           ((vma)->vm_private_data)
#define NV_VMA_FILE(vma)              ((vma)->vm_file)

#define NV_DEVICE_MINOR_NUMBER(x)     minor((x)->i_rdev)
#if !defined(NV_VMWARE)
#define NV_CONTROL_DEVICE_MINOR       255
#endif
#define NV_IS_CONTROL_DEVICE(x)       (minor((x)->i_rdev) ==  \
                                      (NV_CONTROL_DEVICE_MINOR - NV_MODULE_INSTANCE))

#define NV_IS_SMU_DEVICE(dev)         (dev->class == (PCI_CLASS_PROCESSOR_CO << 8))
#define NV_PCI_DEVICE_ID_SMU          0x0aa3

#define NV_PCI_DISABLE_DEVICE(dev)                            \
    {                                                         \
        NvU16 __cmd[2];                                       \
        pci_read_config_word((dev), PCI_COMMAND, &__cmd[0]);  \
        pci_disable_device(dev);                              \
        pci_read_config_word((dev), PCI_COMMAND, &__cmd[1]);  \
        __cmd[1] |= PCI_COMMAND_MEMORY;                       \
        pci_write_config_word((dev), PCI_COMMAND,             \
                (__cmd[1] | (__cmd[0] & PCI_COMMAND_IO)));    \
    }

#define NV_PCI_RESOURCE_START(dev, bar) pci_resource_start(dev, (bar))
#define NV_PCI_RESOURCE_SIZE(dev, bar)  pci_resource_len(dev, (bar))
#define NV_PCI_RESOURCE_FLAGS(dev, bar) pci_resource_flags(dev, (bar))

#if defined(NVCPU_X86)
#define NV_PCI_RESOURCE_VALID(dev, bar)                                      \
    ((NV_PCI_RESOURCE_START(dev, bar) != 0) &&                               \
     (NV_PCI_RESOURCE_SIZE(dev, bar) != 0) &&                                \
     (!((NV_PCI_RESOURCE_FLAGS(dev, bar) & PCI_BASE_ADDRESS_MEM_TYPE_64) &&  \
       ((NV_PCI_RESOURCE_START(dev, bar) >> PAGE_SHIFT) > 0xfffffULL))))
#else
#define NV_PCI_RESOURCE_VALID(dev, bar)                                      \
    ((NV_PCI_RESOURCE_START(dev, bar) != 0) &&                               \
     (NV_PCI_RESOURCE_SIZE(dev, bar) != 0))
#endif

#if defined(NV_PCI_DOMAIN_NR_PRESENT)
#define NV_PCI_DOMAIN_NUMBER(dev)     (NvU32)pci_domain_nr(dev->bus)
#else
#define NV_PCI_DOMAIN_NUMBER(dev)     (0)
#endif
#define NV_PCI_BUS_NUMBER(dev)        (dev)->bus->number
#define NV_PCI_DEVFN(dev)             (dev)->devfn
#define NV_PCI_SLOT_NUMBER(dev)       PCI_SLOT(NV_PCI_DEVFN(dev))

#if defined(NV_PCI_GET_CLASS_PRESENT)
#define NV_PCI_DEV_PUT(dev)                    pci_dev_put(dev)
#define NV_PCI_GET_DEVICE(vendor,device,from)  pci_get_device(vendor,device,from)
#define NV_PCI_GET_CLASS(class,from)           pci_get_class(class,from)
#else
#define NV_PCI_DEV_PUT(dev)
#define NV_PCI_GET_DEVICE(vendor,device,from)  pci_find_device(vendor,device,from)
#define NV_PCI_GET_CLASS(class,from)           pci_find_class(class,from)
#endif

#if defined(CONFIG_X86_UV) && defined(NV_CONFIG_X86_UV)
#define NV_GET_DOMAIN_BUS_AND_SLOT(domain,bus,devfn)                        \
   ({                                                                       \
        struct pci_dev *__dev = NULL;                                       \
        while ((__dev = NV_PCI_GET_DEVICE(PCI_VENDOR_ID_NVIDIA,             \
                    PCI_ANY_ID, __dev)) != NULL)                            \
        {                                                                   \
            if ((NV_PCI_DOMAIN_NUMBER(__dev) == domain) &&                  \
                (NV_PCI_BUS_NUMBER(__dev) == bus) &&                        \
                (NV_PCI_DEVFN(__dev) == devfn))                             \
            {                                                               \
                break;                                                      \
            }                                                               \
        }                                                                   \
        if (__dev == NULL)                                                  \
        {                                                                   \
            while ((__dev = NV_PCI_GET_CLASS((PCI_CLASS_BRIDGE_HOST << 8),  \
                        __dev)) != NULL)                                    \
            {                                                               \
                if ((NV_PCI_DOMAIN_NUMBER(__dev) == domain) &&              \
                    (NV_PCI_BUS_NUMBER(__dev) == bus) &&                    \
                    (NV_PCI_DEVFN(__dev) == devfn))                         \
                {                                                           \
                    break;                                                  \
                }                                                           \
            }                                                               \
        }                                                                   \
        if (__dev == NULL)                                                  \
        {                                                                   \
            while ((__dev = NV_PCI_GET_CLASS((PCI_CLASS_BRIDGE_PCI << 8),   \
                        __dev)) != NULL)                                    \
            {                                                               \
                if ((NV_PCI_DOMAIN_NUMBER(__dev) == domain) &&              \
                    (NV_PCI_BUS_NUMBER(__dev) == bus) &&                    \
                    (NV_PCI_DEVFN(__dev) == devfn))                         \
                {                                                           \
                    break;                                                  \
                }                                                           \
            }                                                               \
        }                                                                   \
        if (__dev == NULL)                                                  \
        {                                                                   \
            while ((__dev = NV_PCI_GET_DEVICE(PCI_ANY_ID, PCI_ANY_ID,       \
                            __dev)) != NULL)                                \
            {                                                               \
                if ((NV_PCI_DOMAIN_NUMBER(__dev) == domain) &&              \
                    (NV_PCI_BUS_NUMBER(__dev) == bus) &&                    \
                    (NV_PCI_DEVFN(__dev) == devfn))                         \
                {                                                           \
                    break;                                                  \
                }                                                           \
            }                                                               \
        }                                                                   \
        __dev;                                                              \
    })
#elif defined(NV_PCI_GET_DOMAIN_BUS_AND_SLOT_PRESENT)
#define NV_GET_DOMAIN_BUS_AND_SLOT(domain,bus, devfn) \
    pci_get_domain_bus_and_slot(domain, bus, devfn)
#elif defined(NV_PCI_GET_CLASS_PRESENT)
#define NV_GET_DOMAIN_BUS_AND_SLOT(domain,bus,devfn)               \
   ({                                                              \
        struct pci_dev *__dev = NULL;                              \
        while ((__dev = NV_PCI_GET_DEVICE(PCI_ANY_ID, PCI_ANY_ID,  \
                    __dev)) != NULL)                               \
        {                                                          \
            if ((NV_PCI_DOMAIN_NUMBER(__dev) == domain) &&         \
                (NV_PCI_BUS_NUMBER(__dev) == bus) &&               \
                (NV_PCI_DEVFN(__dev) == devfn))                    \
            {                                                      \
                break;                                             \
            }                                                      \
        }                                                          \
        __dev;                                                     \
    })
#else
#define NV_GET_DOMAIN_BUS_AND_SLOT(domain,bus,devfn) pci_find_slot(bus,devfn)
#endif

#define NV_PRINT_AT(nv_debug_level,at)                                           \
    {                                                                            \
        nv_printf(nv_debug_level,                                                \
            "NVRM: VM: %s:%d: 0x%p, %d page(s), count = %d, flags = 0x%08x, "    \
            "page_table = 0x%p\n",  __FUNCTION__, __LINE__, at,                  \
            at->num_pages, NV_ATOMIC_READ(at->usage_count),                      \
            at->flags, at->page_table);                                          \
    }

#define NV_PRINT_VMA(nv_debug_level,vma)                                                 \
    {                                                                                    \
        nv_printf(nv_debug_level,                                                        \
            "NVRM: VM: %s:%d: 0x%lx - 0x%lx, 0x%08x bytes @ 0x%016llx, 0x%p, 0x%p\n",    \
            __FUNCTION__, __LINE__, vma->vm_start, vma->vm_end, NV_VMA_SIZE(vma),        \
            NV_VMA_OFFSET(vma), NV_VMA_PRIVATE(vma), NV_VMA_FILE(vma));                  \
    }

/*
 * On Linux 2.6, we support both APM and ACPI power management. On Linux
 * 2.4, we support APM, only. ACPI support has been back-ported to the
 * Linux 2.4 kernel, but the Linux 2.4 driver model is not sufficient for
 * full ACPI support: it may work with some systems, but not reliably
 * enough for us to officially support this configuration.
 *
 * We support two Linux kernel power managment interfaces: the original
 * pm_register()/pm_unregister() on Linux 2.4 and the device driver model
 * backed PCI driver power management callbacks introduced with Linux
 * 2.6.
 *
 * The code below determines which interface to support on this kernel
 * version, if any; if built for Linux 2.6, it will also determine if the
 * kernel comes with ACPI or APM power management support.
 */
#if !defined(NV_VMWARE) && defined(CONFIG_PM)
#define NV_PM_SUPPORT_DEVICE_DRIVER_MODEL
#if (defined(CONFIG_APM) || defined(CONFIG_APM_MODULE)) && !defined(CONFIG_ACPI)
#define NV_PM_SUPPORT_NEW_STYLE_APM
#endif
#endif

/*
 * On Linux 2.6 kernels >= 2.6.11, the PCI subsystem provides a new
 * interface that allows PCI drivers to determine the correct power state
 * for a given system power state; our suspend/resume callbacks now use
 * this interface and operate on PCI power state defines.
 *
 * Define these new PCI power state #define's here for compatibility with
 * older Linux 2.6 kernels.
 */
#if !defined(PCI_D0)
#define PCI_D0 PM_SUSPEND_ON
#define PCI_D3hot PM_SUSPEND_MEM
#endif

#if !defined(NV_PM_MESSAGE_T_PRESENT)
typedef u32 pm_message_t;
#endif

#ifndef minor
# define minor(x) MINOR(x)
#endif

#if defined(cpu_relax)
#define NV_CPU_RELAX() cpu_relax()
#else
#define NV_CPU_RELAX() barrier()
#endif

#ifndef IRQ_RETVAL
typedef void irqreturn_t;
#define IRQ_RETVAL(a)
#endif

#if !defined(PCI_COMMAND_SERR)
#define PCI_COMMAND_SERR            0x100
#endif
#if !defined(PCI_COMMAND_INTX_DISABLE)
#define PCI_COMMAND_INTX_DISABLE    0x400
#endif

#ifndef PCI_CAP_ID_EXP
#define PCI_CAP_ID_EXP 0x10
#endif

/*
 * On Linux on PPC64LE enable basic support for Linux PCI error recovery (see
 * Documentation/PCI/pci-error-recovery.txt). Currently RM only supports error
 * notification and data collection, not actual recovery of the device.
 */
#if defined(NVCPU_PPC64LE)
#define NV_PCI_ERROR_RECOVERY
#define NV_PCI_ERS_BUFFER_SIZE  0x1000
#endif

/*
 * Early 2.6 kernels have acquire_console_sem, but from 2.6.38+ it was
 * renamed to console_lock.
 */
#if defined(NV_ACQUIRE_CONSOLE_SEM_PRESENT)
#define NV_ACQUIRE_CONSOLE_SEM() acquire_console_sem()
#define NV_RELEASE_CONSOLE_SEM() release_console_sem()
#elif defined(NV_CONSOLE_LOCK_PRESENT)
#define NV_ACQUIRE_CONSOLE_SEM() console_lock()
#define NV_RELEASE_CONSOLE_SEM() console_unlock()
#else
#if !defined(NV_VMWARE)
#error "console lock api unrecognized!."
#else
#define NV_ACQUIRE_CONSOLE_SEM()
#define NV_RELEASE_CONSOLE_SEM()
#endif
#endif

#if defined(NVCPU_PPC64LE)
/*
 * Linux kernel-4.6+ use H_PAGE instead of _PAGE
 */
#if defined(_PAGE_4K_PFN)
#define NV_PAGE_4K_PFN _PAGE_4K_PFN
#elif defined(H_PAGE_4K_PFN)
#define NV_PAGE_4K_PFN H_PAGE_4K_PFN
#else
#undef NV_PAGE_4K_PFN
#endif
#endif

/*
 * If the host OS has page sizes larger than 4KB, we may have a security
 * problem. Registers are typically grouped in 4KB pages, but if there are
 * larger pages, then the smallest userspace mapping possible (e.g., a page)
 * may give more access than intended to the user.
 *
 * The kernel may have a workaround for this, by providing a method to isolate
 * a single 4K page in a given mapping.
 */
#if (PAGE_SIZE > NV_RM_PAGE_SIZE)
#if defined(NVCPU_PPC64LE) && defined(NV_PAGE_4K_PFN)

typedef struct nv_mmap_isolation_s {
    NvP64 access_start;
    NvU64 access_len;
    NvP64 mmap_start;
    NvU64 mmap_len;
} nv_mmap_isolation_t;

#define NV_4K_PAGE_ISOLATION_PRESENT
#define NV_4K_PAGE_ISOLATION_REQUIRED(addr, size)                             \
    (((size) <= NV_RM_PAGE_SIZE) &&                                           \
        (((address) >> NV_RM_PAGE_SHIFT) ==                                   \
            (((address) + (size) - 1) >> NV_RM_PAGE_SHIFT)))
#define NV_4K_PAGE_ISOLATION_MMAP_ADDR(addr)                                  \
    ((NvP64)((void *)(((address) >> NV_RM_PAGE_SHIFT) << PAGE_SHIFT)))
#define NV_4K_PAGE_ISOLATION_MMAP_LEN(size)     PAGE_SIZE
#define NV_4K_PAGE_ISOLATION_ACCESS_START(addr)                               \
    ((NvP64)((void *)((addr) & ~NV_RM_PAGE_MASK)))
#define NV_4K_PAGE_ISOLATION_ACCESS_LEN(addr, size)                           \
    ((((address) & NV_RM_PAGE_MASK) + size + NV_RM_PAGE_MASK) &               \
        ~NV_RM_PAGE_MASK)
#define NV_PROT_4K_PAGE_ISOLATION NV_PAGE_4K_PFN
#else
#error "The kernel provides no known mechanism to isolate 4KB page mappings!"
#endif
#endif

#if defined(NV_VM_INSERT_PAGE_PRESENT)
#define NV_VM_INSERT_PAGE(vma, addr, page) \
    vm_insert_page(vma, addr, page)
#endif

#if !defined(NV_VMWARE)
static inline int nv_remap_page_range(struct vm_area_struct *vma,
    unsigned long virt_addr, NvU64 phys_addr, NvU64 size, pgprot_t prot)
{
    int ret = -1;
#if defined(NV_REMAP_PFN_RANGE_PRESENT)
#if defined(NV_4K_PAGE_ISOLATION_PRESENT) && defined(NV_PROT_4K_PAGE_ISOLATION)
    if ((size == PAGE_SIZE) &&
        ((pgprot_val(prot) & NV_PROT_4K_PAGE_ISOLATION) != 0))
    {
        /*
         * remap_4k_pfn() hardcodes the length to a single OS page, and checks
         * whether applying the page isolation workaround will cause PTE
         * corruption (in which case it will fail, and this is an unsupported
         * configuration).
         */
        ret = remap_4k_pfn(vma, virt_addr, (phys_addr >> PAGE_SHIFT), prot);
    }
    else
#endif
    {
        ret = remap_pfn_range(vma, virt_addr, (phys_addr >> PAGE_SHIFT), size,
            prot);
    }
#else
    /* 
     * remap_page_range() was replaced by remap_pfn_range() in 2.6.10, but we
     * still support 2.6.9.
     */
    ret = remap_page_range(vma, virt_addr, phys_addr, size, prot);
#endif /* defined(NV_REMAP_PFN_RANGE_PRESENT) */
    return ret;
}

static inline int nv_io_remap_page_range(struct vm_area_struct *vma,
    NvU64 phys_addr, NvU64 size, NvU32 extra_prot)
{
    int ret = -1;
#if !defined(NV_XEN_SUPPORT_FULLY_VIRTUALIZED_KERNEL)
    ret = nv_remap_page_range(vma, vma->vm_start, phys_addr, size,
        __pgprot(pgprot_val(vma->vm_page_prot) | extra_prot));
#else
    ret = io_remap_pfn_range(vma, vma->vm_start, (phys_addr >> PAGE_SHIFT),
        size, __pgprot(pgprot_val(vma->vm_page_prot) | extra_prot));
#endif
    return ret;
}
#endif /* !defined(NV_VMWARE) */

#define NV_PAGE_MASK    (NvU64)(long)PAGE_MASK

#define NV_PGD_OFFSET(address, kernel, mm)              \
   ({                                                   \
        struct mm_struct *__mm = (mm);                  \
        pgd_t *__pgd;                                   \
        if (!kernel)                                    \
            __pgd = pgd_offset(__mm, address);          \
        else                                            \
            __pgd = pgd_offset_k(address);              \
        __pgd;                                          \
    })

#define NV_PGD_PRESENT(pgd)                             \
   ({                                                   \
         if ((pgd != NULL) &&                           \
             (pgd_bad(*pgd) || pgd_none(*pgd)))         \
            /* static */ pgd = NULL;                    \
         pgd != NULL;                                   \
    })

#if defined(pmd_offset_map)
#define NV_PMD_OFFSET(address, pgd)                     \
   ({                                                   \
        pmd_t *__pmd;                                   \
        __pmd = pmd_offset_map(pgd, address);           \
   })
#define NV_PMD_UNMAP(pmd) pmd_unmap(pmd);
#else
#if defined(PUD_SHIFT) /* 4-level pgtable */
#define NV_PMD_OFFSET(address, pgd)                     \
   ({                                                   \
        pmd_t *__pmd = NULL;                            \
        pud_t *__pud;                                   \
        __pud = pud_offset(pgd, address);               \
        if ((__pud != NULL) &&                          \
            !(pud_bad(*__pud) || pud_none(*__pud)))     \
            __pmd = pmd_offset(__pud, address);         \
        __pmd;                                          \
    })
#else /* 3-level pgtable */
#define NV_PMD_OFFSET(address, pgd)                     \
   ({                                                   \
        pmd_t *__pmd;                                   \
        __pmd = pmd_offset(pgd, address);               \
    })
#endif
#define NV_PMD_UNMAP(pmd)
#endif

#define NV_PMD_PRESENT(pmd)                             \
   ({                                                   \
        if ((pmd != NULL) &&                            \
            (pmd_bad(*pmd) || pmd_none(*pmd)))          \
        {                                               \
            NV_PMD_UNMAP(pmd);                          \
            pmd = NULL; /* mark invalid */              \
        }                                               \
        pmd != NULL;                                    \
    })

#if defined(pte_offset_atomic)
#define NV_PTE_OFFSET(address, pmd)                     \
   ({                                                   \
        pte_t *__pte;                                   \
        __pte = pte_offset_atomic(pmd, address);        \
        NV_PMD_UNMAP(pmd); __pte;                       \
    })
#define NV_PTE_UNMAP(pte) pte_kunmap(pte);
#elif defined(pte_offset)
#define NV_PTE_OFFSET(address, pmd)                     \
   ({                                                   \
        pte_t *__pte;                                   \
        __pte = pte_offset(pmd, address);               \
        NV_PMD_UNMAP(pmd); __pte;                       \
    })
#define NV_PTE_UNMAP(pte)
#else
#define NV_PTE_OFFSET(address, pmd)                     \
   ({                                                   \
        pte_t *__pte;                                   \
        __pte = pte_offset_map(pmd, address);           \
        NV_PMD_UNMAP(pmd); __pte;                       \
    })
#define NV_PTE_UNMAP(pte) pte_unmap(pte);
#endif

#define NV_PTE_PRESENT(pte)                             \
   ({                                                   \
        if ((pte != NULL) && !pte_present(*pte))        \
        {                                               \
            NV_PTE_UNMAP(pte);                          \
            pte = NULL; /* mark invalid */              \
        }                                               \
        pte != NULL;                                    \
    })

#define NV_PTE_VALUE(pte)                               \
   ({                                                   \
        unsigned long __pte_value = pte_val(*pte);      \
        NV_PTE_UNMAP(pte);                              \
        __pte_value;                                    \
    })

static inline int nv_calc_order(unsigned int size)
    {
        int order = 0;
        while ( ((1 << order) * PAGE_SIZE) < (size))
        {
            order++;
        }
        return order;
    }

#if !defined(NV_VMWARE)
#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
/* mark memory UC-, rather than UC (don't use _PAGE_PWT) */
static inline pgprot_t pgprot_noncached_weak(pgprot_t old_prot)
    {
        pgprot_t new_prot = old_prot;
        if (boot_cpu_data.x86 > 3)
            new_prot = __pgprot(pgprot_val(old_prot) | _PAGE_PCD);
        return new_prot;
    }

#if !defined (pgprot_noncached)
static inline pgprot_t pgprot_noncached(pgprot_t old_prot)
    {
        pgprot_t new_prot = old_prot;
        if (boot_cpu_data.x86 > 3)
            new_prot = __pgprot(pgprot_val(old_prot) | _PAGE_PCD | _PAGE_PWT);
        return new_prot;
    }
#endif
static inline pgprot_t pgprot_modify_writecombine(pgprot_t old_prot)
    {
        pgprot_t new_prot = old_prot;
        pgprot_val(new_prot) &= ~(_PAGE_PSE | _PAGE_PCD | _PAGE_PWT);
        new_prot = __pgprot(pgprot_val(new_prot) | _PAGE_PWT);
        return new_prot;
    }
#endif /* defined(NVCPU_X86) || defined(NVCPU_X86_64) */
#endif /* !defined(NV_VMWARE) */

#if defined(NVCPU_AARCH64)
/*
 * Don't rely on the kernel's definition of pgprot_noncached(), as on 64-bit
 * ARM that's not for system memory, but device memory instead.
 */
#define NV_PGPROT_UNCACHED(old_prot)    \
    __pgprot_modify(old_prot, PTE_ATTRINDX_MASK, PTE_ATTRINDX(MT_NORMAL_NC))
#else
#define NV_PGPROT_UNCACHED(old_prot)          pgprot_noncached(old_prot)
#endif

#if defined(NVCPU_ARM)
/*
 * Cortex-A15 requires BAR1 accesses to be uncached device.
 * The 32-bit ARM version of pgprot_noncached() notably doesn't add any device
 * bits, so we should use something different for framebuffer memory.
 */
#define NV_PROT_UNCACHED_DEVICE     (__PAGE_SHARED | L_PTE_DIRTY |            \
                                     L_PTE_SHARED | L_PTE_MT_DEV_SHARED)
#define NV_PGPROT_UNCACHED_DEVICE(old_prot)                                   \
    __pgprot_modify(old_prot, L_PTE_MT_MASK, NV_PROT_UNCACHED_DEVICE)
#define NV_PROT_WRITE_COMBINED_DEVICE   (__PAGE_SHARED | L_PTE_DIRTY |        \
                                         L_PTE_MT_DEV_WC)
#define NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)                             \
    __pgprot_modify(old_prot, L_PTE_MT_MASK, NV_PROT_WRITE_COMBINED_DEVICE)
#define NV_PGPROT_WRITE_COMBINED(old_prot)      pgprot_writecombine(old_prot)
#define NV_PGPROT_READ_ONLY(old_prot)                                         \
    __pgprot_modify(old_prot, 0, pgprot_val(__PAGE_READONLY))
#else
#define NV_PGPROT_UNCACHED_DEVICE(old_prot)     pgprot_noncached(old_prot)
#if defined(NVCPU_AARCH64)
#define NV_PROT_WRITE_COMBINED_DEVICE   (PROT_DEFAULT | PTE_PXN | PTE_UXN |   \
                                         PTE_ATTRINDX(MT_DEVICE_GRE))
#define NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)                             \
    __pgprot_modify(old_prot, PTE_ATTRINDX_MASK, NV_PROT_WRITE_COMBINED_DEVICE)
#define NV_PGPROT_WRITE_COMBINED(old_prot)      NV_PGPROT_UNCACHED(old_prot)
#define NV_PGPROT_READ_ONLY(old_prot)                                         \
            __pgprot_modify(old_prot, 0, PTE_RDONLY)
#elif defined(NVCPU_X86) || defined(NVCPU_X86_64)
#define NV_PGPROT_UNCACHED_WEAK(old_prot)       pgprot_noncached_weak(old_prot)
#define NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)                             \
    pgprot_modify_writecombine(old_prot)
#define NV_PGPROT_WRITE_COMBINED(old_prot)                                    \
    NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)
#define NV_PGPROT_READ_ONLY(old_prot)                                         \
    __pgprot(pgprot_val((old_prot)) & ~_PAGE_RW)
#elif defined(NVCPU_PPC64LE)
#define NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)                             \
    pgprot_writecombine(old_prot)
#define NV_PGPROT_WRITE_COMBINED(old_prot)                                    \
    NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)
#define NV_PGPROT_READ_ONLY(old_prot)                                         \
    __pgprot(pgprot_val((old_prot)) & ~_PAGE_RW)
#else
/* Writecombine is not supported */
#undef NV_PGPROT_WRITE_COMBINED_DEVICE(old_prot)
#undef NV_PGPROT_WRITE_COMBINED(old_prot)
#define NV_PGPROT_READ_ONLY(old_prot)
#endif
#endif

#if defined(NVCPU_FAMILY_ARM) || defined(NVCPU_PPC64LE)
#define NV_ALLOW_WRITE_COMBINING(mt)    1
#elif (defined(NVCPU_X86) || defined(NVCPU_X86_64))
#if defined(NV_ENABLE_PAT_SUPPORT)
#define NV_ALLOW_WRITE_COMBINING(mt)    \
    ((nv_pat_mode != NV_PAT_MODE_DISABLED) && \
     ((mt) != NV_MEMORY_TYPE_REGISTERS))
#else
#define NV_ALLOW_WRITE_COMBINING(mt)    0
#endif
#endif

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
/*
 * RAM is cached on Linux by default, we can assume there's
 * nothing to be done here. This is not the case for the
 * other memory spaces: we will have made an attempt to add
 * a WC MTRR for the frame buffer.
 *
 * If a WC MTRR is present, we can't satisfy the WB mapping
 * attempt here, since the achievable effective memory
 * types in that case are WC and UC, if not it's typically
 * UC (MTRRdefType is UC); we could only satisfy WB mapping
 * requests with a WB MTRR.
 */
#define NV_ALLOW_CACHING(mt)            ((mt) == NV_MEMORY_TYPE_SYSTEM)
#else
#define NV_ALLOW_CACHING(mt)            ((mt) != NV_MEMORY_TYPE_REGISTERS)
#endif

typedef struct nv_pte_s {
    NvU64           phys_addr;
    unsigned long   virt_addr;
    NvU64           dma_addr;
#ifdef CONFIG_XEN
    unsigned int    guest_pfn;
#endif
#ifdef NV_SG_MAP_BUFFERS
    NvBool          dma_mapped;
    struct scatterlist sg_list;
#endif
    unsigned int    page_count;
} nv_pte_t;

typedef struct nv_alloc_s {
    struct nv_alloc_s *next;
    struct pci_dev    *dev;
    atomic_t       usage_count;
    unsigned int   flags;
    unsigned int   num_pages;
    unsigned int   order;
    unsigned int   size;
    nv_pte_t     **page_table;          /* list of physical pages allocated */
    unsigned int   pid;
    NvU64         guest_id;             /* id of guest VM */
} nv_alloc_t;

#define NV_ALLOC_TYPE_PCI      (1<<0)
#define NV_ALLOC_TYPE_CONTIG   (1<<2)
#define NV_ALLOC_TYPE_GUEST    (1<<3)
#define NV_ALLOC_TYPE_ZEROED   (1<<4)
#define NV_ALLOC_TYPE_ALIASED  (1<<5)

#define NV_ALLOC_MAPPING_SHIFT      16
#define NV_ALLOC_MAPPING(flags)     (((flags)>>NV_ALLOC_MAPPING_SHIFT)&0xff)
#define NV_ALLOC_ENC_MAPPING(flags) ((flags)<<NV_ALLOC_MAPPING_SHIFT)

#define NV_ALLOC_MAPPING_CACHED(flags)        (NV_ALLOC_MAPPING(flags) == NV_MEMORY_CACHED)
#define NV_ALLOC_MAPPING_UNCACHED(flags)      (NV_ALLOC_MAPPING(flags) == NV_MEMORY_UNCACHED)
#define NV_ALLOC_MAPPING_WRITECOMBINED(flags) (NV_ALLOC_MAPPING(flags) == NV_MEMORY_WRITECOMBINED)

#define NV_ALLOC_MAPPING_CONTIG(flags)  ((flags) & NV_ALLOC_TYPE_CONTIG)
#define NV_ALLOC_MAPPING_GUEST(flags)   ((flags) & NV_ALLOC_TYPE_GUEST)
#define NV_ALLOC_MAPPING_ALIASED(flags) ((flags) & NV_ALLOC_TYPE_ALIASED)

static inline NvU32 nv_alloc_init_flags(int cached, int contiguous, int zeroed)
{
    NvU32 flags = NV_ALLOC_ENC_MAPPING(cached);
    flags |= NV_ALLOC_TYPE_PCI;
    if (contiguous)
        flags |= NV_ALLOC_TYPE_CONTIG;
    if (zeroed)
        flags |= NV_ALLOC_TYPE_ZEROED;
#if defined(NVCPU_FAMILY_ARM)
    if (!NV_ALLOC_MAPPING_CACHED(flags))
        flags |= NV_ALLOC_TYPE_ALIASED;
#endif
    return flags;
}

/*
 * TODO: Bug 1522381 will allow us to move these mapping relationships into
 *       common code.
 */
typedef struct nv_dma_map_s {
    struct page **user_pages;
    NvU64 page_count;
    NvU64 sg_map_count;
#if defined(NV_SG_TABLE_PRESENT)
    struct sg_table sgt;
#else
    struct scatterlist *sgl;
#endif
    struct pci_dev *dev;
} nv_dma_map_t;

#if defined(NV_SG_TABLE_PRESENT)
#define NV_DMA_MAP_SCATTERLIST(dm)          dm->sgt.sgl
#define NV_DMA_MAP_SCATTERLIST_LENGTH(dm)   dm->sgt.orig_nents
#else
#define NV_DMA_MAP_SCATTERLIST(dm)          dm->sgl
#define NV_DMA_MAP_SCATTERLIST_LENGTH(dm)   dm->page_count
#endif

#if defined(for_each_sg)
    #define NV_FOR_EACH_DMA_MAP_SG(d, s, i)                                   \
        for_each_sg(NV_DMA_MAP_SCATTERLIST((d)), (s), (d)->sg_map_count, (i))
#else
    #define NV_FOR_EACH_DMA_MAP_SG(d, s, i)                                   \
        for ((i) = 0, (s) = &NV_DMA_MAP_SCATTERLIST(d)[0];                    \
             (i) < (d)->sg_map_count; (s) = &NV_DMA_MAP_SCATTERLIST(d)[++i])
#endif

#if defined(NV_SG_ALLOC_TABLE_FROM_PAGES_PRESENT)
    #define NV_ALLOC_DMA_MAP_SCATTERLIST(dm)                                  \
        ((sg_alloc_table_from_pages(&dm->sgt, dm->user_pages, dm->page_count, \
            0, dm->page_count * PAGE_SIZE, NV_GFP_KERNEL) == 0) ? RM_OK :     \
                RM_ERR_OPERATING_SYSTEM)

#else /* !defined(NV_SG_ALLOC_TABLE_FROM_PAGES_PRESENT) */
    #if defined(NV_SG_TABLE_PRESENT)
        #if defined(NV_SG_ALLOC_TABLE_PRESENT)
            #define NV_ALLOC_DMA_MAP_SCATTERLIST(dm)                          \
                ((sg_alloc_table(&dm->sgt, dm->page_count, NV_GFP_KERNEL)) == \
                    0 ? RM_OK : RM_ERR_OPERATING_SYSTEM)

        #else
            #error "No known allocation function for sg_table present!"
        #endif
    #else /* !defined(NV_SG_TABLE_PRESENT) */
        #define NV_ALLOC_DMA_MAP_SCATTERLIST(dm)                              \
            os_alloc_mem((void **)&dm->sgl,                                   \
                dm->page_count * sizeof(struct scatterlist))

    #endif /* defined(NV_SG_TABLE_PRESENT) */

#endif /* defined(NV_SG_ALLOC_TABLE_FROM_PAGES_PRESENT) */

typedef struct work_struct nv_task_t;

typedef struct nv_work_s {
    nv_task_t task;
    void *data;
} nv_work_t;

#define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)
#define NV_TASKQUEUE_FLUSH()                           \
    flush_scheduled_work();
#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)
#define NV_TASKQUEUE_INIT(tq,handler,data)             \
    {                                                  \
        struct work_struct __work =                    \
            __WORK_INITIALIZER(*(tq), handler);        \
        *(tq) = __work;                                \
    }
#define NV_TASKQUEUE_DATA_T nv_task_t
#define NV_TASKQUEUE_UNPACK_DATA(tq)                   \
    container_of((tq), nv_work_t, task)
#elif (NV_INIT_WORK_ARGUMENT_COUNT == 3)
#define NV_TASKQUEUE_INIT(tq,handler,data)             \
    {                                                  \
        struct work_struct __work =                    \
            __WORK_INITIALIZER(*(tq), handler, data);  \
        *(tq) = __work;                                \
    }
#define NV_TASKQUEUE_DATA_T void
#define NV_TASKQUEUE_UNPACK_DATA(tq) (nv_work_t *)(tq)
#else
#error "NV_INIT_WORK_ARGUMENT_COUNT value unrecognized!"
#endif

#define NV_MAX_REGISTRY_KEYS_LENGTH   512

/* linux-specific version of old nv_state_t */
/* this is a general os-specific state structure. the first element *must* be
   the general state structure, for the generic unix-based code */
typedef struct nv_linux_state_s {
    nv_state_t nv_state;
    atomic_t usage_count;

    struct pci_dev *dev;

    nv_stack_t *timer_sp;
    nv_stack_t *isr_sp;
    nv_stack_t *pci_cfgchk_sp;
    nv_stack_t *isr_bh_sp;

    char registry_keys[NV_MAX_REGISTRY_KEYS_LENGTH];

    /* keep track of any pending bottom halfes */
    struct tasklet_struct tasklet;
    nv_work_t work;

    /* get a timer callback every second */
    struct timer_list rc_timer;

    /* lock for linux-specific data, not used by core rm */
    struct semaphore ldata_lock;

    /* proc directory information */
    struct proc_dir_entry *proc_dir;

    NvU32 minor_num;
    struct nv_linux_state_s *next;

    /* DRM private information */
    struct drm_device *drm;
} nv_linux_state_t;

#if defined(NV_LINUX_ACPI_EVENTS_SUPPORTED)
/*
 * acpi data storage structure
 *
 * This structure retains the pointer to the device,
 * and any other baggage we want to carry along
 *
 */
#define NV_MAXNUM_DISPLAY_DEVICES 8

typedef struct
{
    acpi_handle dev_handle;
    int dev_id;
} nv_video_t;

typedef struct
{
    nv_stack_t *sp;
    struct acpi_device *device;

    nv_video_t pNvVideo[NV_MAXNUM_DISPLAY_DEVICES];

    int notify_handler_installed;
    int default_display_mask;
} nv_acpi_t;

#endif

/*
 * file-private data
 * hide a pointer to our data structures in a file-private ptr
 * there are times we need to grab this data back from the file
 * data structure..
 */

typedef struct nvidia_event
{
    struct nvidia_event *next;
    nv_event_t event;
} nvidia_event_t;

typedef enum
{
    NV_FOPS_STACK_INDEX_MMAP,
    NV_FOPS_STACK_INDEX_IOCTL,
    NV_FOPS_STACK_INDEX_PROCFS,
    NV_FOPS_STACK_INDEX_COUNT
} nvidia_entry_point_index_t;

typedef struct
{
    nv_stack_t *sp;
    nv_stack_t *fops_sp[NV_FOPS_STACK_INDEX_COUNT];
    struct semaphore fops_sp_lock[NV_FOPS_STACK_INDEX_COUNT];
    nv_alloc_t *free_list;
    void *nvptr;
    void *proc_data;
    void *data;
    nvidia_event_t *event_head, *event_tail;
    int event_pending;
    nv_spinlock_t fp_lock;
    wait_queue_head_t waitqueue;
    off_t off;
    NvU32 minor_num;
} nv_file_private_t;

#define NV_SET_FILE_PRIVATE(filep,data) ((filep)->private_data = (data))
#define NV_GET_FILE_PRIVATE(filep) ((nv_file_private_t *)(filep)->private_data)

/* for the card devices */
#define NV_GET_NVL_FROM_FILEP(filep)    (NV_GET_FILE_PRIVATE(filep)->nvptr)
#define NV_GET_NVL_FROM_NV_STATE(nv)    ((nv_linux_state_t *)nv->os_state)

#define NV_STATE_PTR(nvl)   (&((nvl)->nv_state))


#define NV_ATOMIC_SET(data,val)         atomic_set(&(data), (val))
#define NV_ATOMIC_INC(data)             atomic_inc(&(data))
#define NV_ATOMIC_DEC(data)             atomic_dec(&(data))
#define NV_ATOMIC_DEC_AND_TEST(data)    atomic_dec_and_test(&(data))
#define NV_ATOMIC_READ(data)            atomic_read(&(data))

#if (defined(CONFIG_X86_LOCAL_APIC) || defined(NVCPU_FAMILY_ARM) || \
     defined(NVCPU_PPC64LE)) && \
    (defined(CONFIG_PCI_MSI) || defined(CONFIG_PCI_USE_VECTOR))
#define NV_LINUX_PCIE_MSI_SUPPORTED
#endif

#if !defined(NV_LINUX_PCIE_MSI_SUPPORTED) || !defined(CONFIG_PCI_MSI)
#define NV_PCI_DISABLE_MSI(dev)
#else
#define NV_PCI_DISABLE_MSI(dev)         pci_disable_msi(dev)
#endif

#if (NV_PCI_SAVE_STATE_ARGUMENT_COUNT == 2)
/*
 * On Linux 2.6.9, pci_(save|restore)_state() requires a storage buffer to be
 * passed in by the caller. This went away in 2.6.10, so until we can drop
 * this support, use the original config space storage buffer for this call.
 */
static inline void nv_pci_save_state(struct pci_dev *dev)
{
    nv_linux_state_t *nvl = pci_get_drvdata(dev);
    nv_state_t *nv = NV_STATE_PTR(nvl);
    pci_save_state(dev, &nv->pci_cfg_space[0]);
}

static inline void nv_pci_restore_state(struct pci_dev *dev)
{
    nv_linux_state_t *nvl = pci_get_drvdata(dev);
    nv_state_t *nv = NV_STATE_PTR(nvl);
    pci_restore_state(dev, &nv->pci_cfg_space[0]);
}
#else
#define nv_pci_save_state(dev)      pci_save_state(dev)
#define nv_pci_restore_state(dev)   pci_restore_state(dev)
#endif

#define NV_PCIE_CFG_MAX_OFFSET 0x1000

#define NV_SHUTDOWN_ADAPTER(sp,nv,nvl)                              \
    {                                                               \
        rm_disable_adapter(sp, nv);                                 \
        tasklet_kill(&nvl->tasklet);                                \
        free_irq(nv->interrupt_line, (void *)nvl);                  \
        if (nv->flags & NV_FLAG_USES_MSI)                           \
            NV_PCI_DISABLE_MSI(nvl->dev);                           \
        rm_shutdown_adapter(sp, nv);                                \
    }

/*
 * Verify that access to PCI configuration space wasn't modified
 * by a third party.  Unfortunately, some X servers disable
 * memory access in PCI configuration space at various times (such
 * as when restoring initial PCI configuration space settings
 * during VT switches or when driving multiple GPUs), which may
 * cause BAR[n] reads/writes to fail and/or inhibit GPU initiator
 * functionality.
 */
#define NV_CHECK_PCI_CONFIG_SPACE(sp,nv,cb,as,mb)                   \
    {                                                               \
        if (!NV_IS_GVI_DEVICE(nv) &&                                \
            (((nv)->flags & NV_FLAG_SKIP_CFG_CHECK) == 0) &&        \
            (((nv)->flags & NV_FLAG_CONTROL) == 0))                 \
        {                                                           \
            if ((nv)->flags & NV_FLAG_USE_BAR0_CFG)                 \
                rm_check_pci_config_space(sp, nv, cb, as, mb);      \
            else                                                    \
                nv_check_pci_config_space(nv, cb);                  \
        }                                                           \
    }

extern int nv_update_memory_types;

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
/*
 * On Linux/x86-64 (and recent Linux/x86) kernels, the PAGE_KERNEL
 * and PAGE_KERNEL_NOCACHE protection bit masks include _PAGE_NX
 * to indicate that the no-execute protection page feature is used
 * for the page in question.
 *
 * We need to be careful to mask out _PAGE_NX when the host system
 * doesn't support this feature or when it's disabled: the kernel
 * may not do this in its implementation of the change_page_attr()
 * interface.
 */
#ifndef X86_FEATURE_NX
#define X86_FEATURE_NX (1*32+20)
#endif
#ifndef boot_cpu_has
#define boot_cpu_has(x) test_bit(x, boot_cpu_data.x86_capability)
#endif
#ifndef MSR_EFER
#define MSR_EFER 0xc0000080
#endif

#if defined(NV_RDMSRQ_PRESENT)
#define NV_READ_MSR(msr, low, high) \
    do { \
        u64 __nv_msr_value = rdmsrq(msr); \
        (low) = (u32)__nv_msr_value; \
        (high) = (u32)(__nv_msr_value >> 32); \
    } while (0)

#define NV_WRITE_MSR(msr, low, high) \
    wrmsrq((msr), ((u64)(high) << 32) | (u32)(low))
#elif defined(NV_RDMSRQ_TWO_ARGS_PRESENT)
#define NV_READ_MSR(msr, low, high) \
    do { \
        u64 __nv_msr_value; \
        rdmsrq((msr), __nv_msr_value); \
        (low) = (u32)__nv_msr_value; \
        (high) = (u32)(__nv_msr_value >> 32); \
    } while (0)

#define NV_WRITE_MSR(msr, low, high) \
    wrmsrq((msr), ((u64)(high) << 32) | (u32)(low))
#else
#define NV_READ_MSR(msr, low, high) \
    do { \
        u64 __nv_msr_value; \
        rdmsrl((msr), __nv_msr_value); \
        (low) = (u32)__nv_msr_value; \
        (high) = (u32)(__nv_msr_value >> 32); \
    } while (0)

#define NV_WRITE_MSR(msr, low, high) \
    wrmsrl((msr), ((u64)(high) << 32) | (u32)(low))
#endif
#ifndef EFER_NX
#define EFER_NX (1 << 11)
#endif
#ifndef _PAGE_NX
#define _PAGE_NX ((NvU64)1 << 63)
#endif
extern NvU64 __nv_supported_pte_mask;
#endif

#include "nv-proto.h"

extern nv_pci_info_t nv_assign_gpu_pci_info[NV_MAX_DEVICES];
extern NvU32 nv_assign_gpu_count;

#define NV_IS_ASSIGN_GPU_PCI_INFO_SPECIFIED()     \
    (!((nv_assign_gpu_pci_info[0].domain == 0) && \
       (nv_assign_gpu_pci_info[0].bus == 0) &&    \
       (nv_assign_gpu_pci_info[0].slot == 0)))


#if defined(CONFIG_PROC_FS)

#if defined(NV_PROC_OPS_PRESENT)
typedef struct proc_ops nv_proc_ops_t;

#define NV_PROC_OPS_SET_OWNER()

#if defined(NV_PROC_OPS_NEW_API_PRESENT)
#define NV_PROC_OPS_OPEN    proc_open
#define NV_PROC_OPS_READ    proc_show
#define NV_PROC_OPS_WRITE   proc_write_buf
#define NV_PROC_OPS_RELEASE proc_release
#else
#define NV_PROC_OPS_OPEN    proc_open
#define NV_PROC_OPS_READ    proc_read
#define NV_PROC_OPS_WRITE   proc_write
#define NV_PROC_OPS_LSEEK   proc_lseek
#define NV_PROC_OPS_RELEASE proc_release
#endif
#else
typedef struct file_operations nv_proc_ops_t;

#define NV_PROC_OPS_SET_OWNER() .owner = THIS_MODULE,

#define NV_PROC_OPS_OPEN    open
#define NV_PROC_OPS_READ    read
#define NV_PROC_OPS_WRITE   write
#define NV_PROC_OPS_LSEEK   llseek
#define NV_PROC_OPS_RELEASE release
#endif

#if defined(NV_PROC_DIR_ENTRY_HAS_OWNER)
#define NV_SET_PROC_ENTRY_OWNER(entry) ((entry)->owner = THIS_MODULE)
#else
#define NV_SET_PROC_ENTRY_OWNER(entry)
#endif

#if defined(NV_PROC_CREATE_DATA_PRESENT)
# define NV_CREATE_PROC_ENTRY(name,mode,parent,fops,__data) \
    proc_create_data(name, mode, parent, fops, __data)
#else
# define NV_CREATE_PROC_ENTRY(name,mode,parent,fops,__data) \
   ({                                                       \
        struct proc_dir_entry *__entry;                     \
        __entry = create_proc_entry(name, mode, parent);    \
        if (__entry != NULL)                                \
        {                                                   \
            NV_SET_PROC_ENTRY_OWNER(__entry);               \
            __entry->proc_fops = fops;                      \
            __entry->data = (__data);                       \
        }                                                   \
        __entry;                                            \
    })
#endif

#define NV_CREATE_PROC_FILE(filename,parent,__name,__data)               \
   ({                                                                    \
        struct proc_dir_entry *__entry;                                  \
        int mode = (S_IFREG | S_IRUGO);                                  \
        const nv_proc_ops_t *fops = &nv_procfs_##__name##_fops;          \
        if (fops->NV_PROC_OPS_WRITE != 0)                                \
            mode |= S_IWUSR;                                             \
        __entry = NV_CREATE_PROC_ENTRY(filename, mode, parent, fops,     \
            __data);                                                     \
        __entry;                                                         \
    })

/*
 * proc_mkdir_mode exists in Linux 2.6.9, but isn't exported until Linux 3.0.
 * Use the older interface instead unless the newer interface is necessary.
 */
#if defined(NV_PROC_REMOVE_PRESENT)
# define NV_PROC_MKDIR_MODE(name, mode, parent)                \
    proc_mkdir_mode(name, mode, parent)
#else
# define NV_PROC_MKDIR_MODE(name, mode, parent)                \
   ({                                                          \
        struct proc_dir_entry *__entry;                        \
        __entry = create_proc_entry(name, mode, parent);       \
        if (__entry != NULL)                                   \
            NV_SET_PROC_ENTRY_OWNER(__entry);                  \
        __entry;                                               \
    })
#endif

#define NV_CREATE_PROC_DIR(name,parent)                        \
   ({                                                          \
        struct proc_dir_entry *__entry;                        \
        int mode = (S_IFDIR | S_IRUGO | S_IXUGO);              \
        __entry = NV_PROC_MKDIR_MODE(name, mode, parent);      \
        __entry;                                               \
    })

#if defined(NV_PDE_DATA_PRESENT)
#define NV_PDE_DATA(inode) pde_data(inode)
#elif defined(NV_PDE_DATA_UPPER_CASE_PRESENT)
#define NV_PDE_DATA(inode) PDE_DATA(inode)
#else
#define NV_PDE_DATA(inode) PDE(inode)->data
#endif

#if defined(NV_PROC_REMOVE_PRESENT)
# define NV_REMOVE_PROC_ENTRY(entry)                           \
    proc_remove(entry);
#else
# define NV_REMOVE_PROC_ENTRY(entry)                           \
    remove_proc_entry(entry->name, entry->parent);
#endif

#if defined(NV_PROC_OPS_NEW_API_PRESENT)
#define NV_DEFINE_PROCFS_SINGLE_FILE(__name) \
    static const nv_proc_ops_t nv_procfs_##__name##_fops = { \
        NV_PROC_OPS_SET_OWNER() \
        .NV_PROC_OPS_READ = nv_procfs_read_##__name, \
    };
#else
#define NV_DEFINE_PROCFS_SINGLE_FILE(__name)                                  \
    static int nv_procfs_open_##__name(                                       \
        struct inode *inode,                                                  \
        struct file *filep                                                    \
    )                                                                         \
    {                                                                         \
        return single_open(filep, nv_procfs_read_##__name,                    \
            NV_PDE_DATA(inode));                                              \
    }                                                                         \
                                                                              \
    static const nv_proc_ops_t nv_procfs_##__name##_fops = {                    \
        NV_PROC_OPS_SET_OWNER()                                               \
        .NV_PROC_OPS_OPEN    = nv_procfs_open_##__name,                         \
        .NV_PROC_OPS_READ    = seq_read,                                      \
        .NV_PROC_OPS_LSEEK   = seq_lseek,                                     \
        .NV_PROC_OPS_RELEASE = single_release,                      \
    };
#endif

#endif  /* CONFIG_PROC_FS */

#if defined(NV_FILE_HAS_INODE)
#define NV_FILE_INODE(file) (file)->f_inode
#else
#define NV_FILE_INODE(file) (file)->f_dentry->d_inode
#endif

/* Stub out UVM in multi-RM builds */

#if (NV_BUILD_MODULE_INSTANCES != 0)
#undef NV_UVM_ENABLE
#undef NV_UVM_NEXT_ENABLE
#endif

#if defined(NV_DOM0_KERNEL_PRESENT)
#define NV_VGX_HYPER
#endif

#if defined(NV_FOR_EACH_ONLINE_NODE_PRESENT)
#define NV_FOR_EACH_ONLINE_NODE(nid)   for_each_online_node(nid)
#else
#define NV_FOR_EACH_ONLINE_NODE(nid)   for (nid = 0; nid < MAX_NUMNODES; nid++)
#endif

static inline NvU64 nv_node_end_pfn(int nid)
{
#if defined(NV_NODE_END_PFN_PRESENT)
    return node_end_pfn(nid);
#else
    return NODE_DATA(nid)->node_start_pfn + node_spanned_pages(nid);
#endif
}

#if defined(NV_MM_HAS_MMAP_LOCK)
#define mmap_sem mmap_lock
#endif

#include <linux/mm.h>
#include <linux/sched.h>
/* get_user_pages
 *
 * The 8-argument version of get_user_pages was deprecated by commit 
 * (2016 Feb 12: cde70140fed8429acf7a14e2e2cbd3e329036653)for the non-remote case 
 * (calling get_user_pages with current and current->mm).
 *
 * Completely moved to the 6 argument version of get_user_pages -
 * 2016 Apr 4: c12d2da56d0e07d230968ee2305aaa86b93a6832
 *
 * write and force parameters were replaced with gup_flags by - 
 * 2016 Oct 12: 768ae309a96103ed02eb1e111e838c87854d8b51
 *
 * A 7-argument version of get_user_pages was introduced into linux-4.4.y by
 * commit 8e50b8b07f462ab4b91bc1491b1c91bd75e4ad40 which cherry-picked the
 * replacement of the write and force parameters with gup_flags
 *
 * Removed vmas parameter from get_user_pages() by commit 7bbf9c8c99
 * ("mm/gup: remove unused vmas parameter from get_user_pages()")
 * in linux-next, expected in v6.5-rc1 (2023-05-17)
 *
 */

#if defined(NV_GET_USER_PAGES_HAS_ARGS_FLAGS)
    #define NV_GET_USER_PAGES(start, nr_pages, flags, pages, vmas) \
        get_user_pages(start, nr_pages, flags, pages)
#elif defined(NV_GET_USER_PAGES_HAS_ARGS_FLAGS_VMAS)
    #define NV_GET_USER_PAGES get_user_pages
#elif defined(NV_GET_USER_PAGES_HAS_ARGS_TSK_FLAGS_VMAS)
    #define NV_GET_USER_PAGES(start, nr_pages, flags, pages, vmas) \
        get_user_pages(current, current->mm, start, nr_pages, flags, pages, vmas)
#else
    static inline long NV_GET_USER_PAGES(unsigned long start,
                                         unsigned long nr_pages,
                                         unsigned int flags,
                                         struct page **pages,
                                         struct vm_area_struct **vmas)
    {
        int write = flags & FOLL_WRITE;
        int force = flags & FOLL_FORCE;

    #if defined(NV_GET_USER_PAGES_HAS_ARGS_WRITE_FORCE_VMAS)
        return get_user_pages(start, nr_pages, write, force, pages, vmas);
    #else
        // NV_GET_USER_PAGES_HAS_ARGS_TSK_WRITE_FORCE_VMAS
        return get_user_pages(current, current->mm, start, nr_pages, write,
                              force, pages, vmas);
    #endif // NV_GET_USER_PAGES_HAS_ARGS_WRITE_FORCE_VMAS
    }
#endif // NV_GET_USER_PAGES_HAS_ARGS_FLAGS

/*
 * get_user_pages_remote() was added by commit 1e9877902dc7
 * ("mm/gup: Introduce get_user_pages_remote()") in v4.6 (2016-02-12).
 *
 * The very next commit cde70140fed8 ("mm/gup: Overload get_user_pages()
 * functions") deprecated the 8-argument version of get_user_pages for the
 * non-remote case (calling get_user_pages with current and current->mm).
 *
 * The guidelines are: call NV_GET_USER_PAGES_REMOTE if you need the 8-argument
 * version that uses something other than current and current->mm. Use
 * NV_GET_USER_PAGES if you are refering to current and current->mm.
 *
 * Note that get_user_pages_remote() requires the caller to hold a reference on
 * the task_struct (if non-NULL and if this API has tsk argument) and the mm_struct.
 * This will always be true when using current and current->mm. If the kernel passes
 * the driver a vma via driver callback, the kernel holds a reference on vma->vm_mm
 * over that callback.
 *
 * get_user_pages_remote() write/force parameters were replaced
 * with gup_flags by commit 9beae1ea8930 ("mm: replace get_user_pages_remote()
 * write/force parameters with gup_flags") in v4.9 (2016-10-13).
 *
 * get_user_pages_remote() added 'locked' parameter by commit 5b56d49fc31d
 * ("mm: add locked parameter to get_user_pages_remote()") in
 * v4.10 (2016-12-14).
 *
 * get_user_pages_remote() removed 'tsk' parameter by
 * commit 64019a2e467a ("mm/gup: remove task_struct pointer for
 * all gup code") in v5.9-rc1 (2020-08-11).
 *
 * Removed vmas parameter from get_user_pages_remote() by commit a4bde14d549 
 * ("mm/gup: remove vmas parameter from get_user_pages_remote()")
 * in linux-next, expected in v6.5-rc1 (2023-05-14)
 *
 */

#if defined(NV_GET_USER_PAGES_REMOTE_PRESENT)
    #if defined(NV_GET_USER_PAGES_REMOTE_HAS_ARGS_FLAGS_LOCKED)
        #define NV_GET_USER_PAGES_REMOTE(mm, start, nr_pages, flags, pages, vmas, locked) \
            get_user_pages_remote(mm, start, nr_pages, flags, pages, locked)

    #elif defined(NV_GET_USER_PAGES_REMOTE_HAS_ARGS_FLAGS_LOCKED_VMAS)
        #define NV_GET_USER_PAGES_REMOTE get_user_pages_remote

    #elif defined(NV_GET_USER_PAGES_REMOTE_HAS_ARGS_TSK_FLAGS_LOCKED_VMAS)
        #define NV_GET_USER_PAGES_REMOTE(mm, start, nr_pages, flags, pages, vmas, locked) \
            get_user_pages_remote(NULL, mm, start, nr_pages, flags, pages, vmas, locked)

    #elif defined(NV_GET_USER_PAGES_REMOTE_HAS_ARGS_TSK_FLAGS_VMAS)
        #define NV_GET_USER_PAGES_REMOTE(mm, start, nr_pages, flags, pages, vmas, locked) \
            get_user_pages_remote(NULL, mm, start, nr_pages, flags, pages, vmas)

    #else
        // NV_GET_USER_PAGES_REMOTE_HAS_ARGS_TSK_WRITE_FORCE_VMAS
        static inline long NV_GET_USER_PAGES_REMOTE(struct mm_struct *mm,
                                                    unsigned long start,
                                                    unsigned long nr_pages,
                                                    unsigned int flags,
                                                    struct page **pages,
                                                    struct vm_area_struct **vmas,
                                                    int *locked)
        {
            int write = flags & FOLL_WRITE;
            int force = flags & FOLL_FORCE;

            return get_user_pages_remote(NULL, mm, start, nr_pages, write, force,
                                         pages, vmas);
        }
    #endif // NV_GET_USER_PAGES_REMOTE_HAS_ARGS_FLAGS_LOCKED
#else
    #if defined(NV_GET_USER_PAGES_HAS_ARGS_TSK_WRITE_FORCE_VMAS)
        static inline long NV_GET_USER_PAGES_REMOTE(struct mm_struct *mm,
                                                    unsigned long start,
                                                    unsigned long nr_pages,
                                                    unsigned int flags,
                                                    struct page **pages,
                                                    struct vm_area_struct **vmas,
                                                    int *locked)
        {
            int write = flags & FOLL_WRITE;
            int force = flags & FOLL_FORCE;

            return get_user_pages(NULL, mm, start, nr_pages, write, force, pages, vmas);
        }

    #else
        #define NV_GET_USER_PAGES_REMOTE(mm, start, nr_pages, flags, pages, vmas, locked) \
            get_user_pages(NULL, mm, start, nr_pages, flags, pages, vmas)
    #endif // NV_GET_USER_PAGES_HAS_ARGS_TSK_WRITE_FORCE_VMAS
#endif // NV_GET_USER_PAGES_REMOTE_PRESENT

#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 15, 0)
#define NV_IS_EXPORT_SYMBOL_GPL___vma_start_write 1
#else
#define NV_IS_EXPORT_SYMBOL_GPL___vma_start_write 0
#endif

#if NV_IS_EXPORT_SYMBOL_GPL___vma_start_write
#define NV_CAN_CALL_VMA_START_WRITE 0
#else // NV_IS_EXPORT_SYMBOL_GPL___vma_start_write
#define NV_CAN_CALL_VMA_START_WRITE 1
#endif

#if !NV_CAN_CALL_VMA_START_WRITE
/*
 * Commit 45ad9f5290dc updated vma_start_write() to call __vma_start_write().
 */
void nv_vma_start_write(struct vm_area_struct *);

static inline void nv_vma_flags_set_word(struct vm_area_struct *vma, unsigned long flags)
{
    nv_vma_start_write(vma);
#if defined(NV_VMA_FLAGS_SET_WORD_PRESENT)
    vma_flags_set_word(&vma->flags, flags);
#else
    ACCESS_PRIVATE(vma, __vm_flags) |= flags;
#endif
}

static inline void nv_vma_flags_clear_word(struct vm_area_struct *vma, unsigned long flags)
{
    nv_vma_start_write(vma);
#if defined(NV_VMA_FLAGS_SET_WORD_PRESENT)
    vma_flags_clear_word(&vma->flags, flags);
#else
    ACCESS_PRIVATE(vma, __vm_flags) &= ~flags;
#endif
}
#endif // !NV_CAN_CALL_VMA_START_WRITE

#if LINUX_VERSION_CODE < KERNEL_VERSION(3, 0, 0)
typedef unsigned long vm_flags_t;
#endif

static inline void nv_vm_flags_set(struct vm_area_struct *vma, vm_flags_t flags)
{
#if !NV_CAN_CALL_VMA_START_WRITE
    nv_vma_flags_set_word(vma, flags);
#elif defined(NV_VM_FLAGS_SET_PRESENT)
    vm_flags_set(vma, flags);
#else
    vma->vm_flags |= flags;
#endif
}

static inline void nv_vm_flags_clear(struct vm_area_struct *vma, vm_flags_t flags)
{
#if !NV_CAN_CALL_VMA_START_WRITE
    nv_vma_flags_clear_word(vma, flags);
#elif defined(NV_VM_FLAGS_SET_PRESENT)
    vm_flags_clear(vma, flags);
#else
    vma->vm_flags &= ~flags;
#endif
}

#endif  /* _NV_LINUX_H_ */

````
### File: `nv.h`

````h
/* _NVRM_COPYRIGHT_BEGIN_
 *
 * Copyright 1999-2014 by NVIDIA Corporation.  All rights reserved.  All
 * information contained herein is proprietary and confidential to NVIDIA
 * Corporation.  Any use, reproduction, or disclosure without the written
 * permission of NVIDIA Corporation is prohibited.
 *
 * _NVRM_COPYRIGHT_END_
 */


#ifndef _NV_H_
#define _NV_H_

#include <nvtypes.h>
#include "nv_stdarg.h"

#if !defined(NV_MIN)
#define NV_MIN(_a,_b) ((_a) < (_b) ? (_a) : (_b))
#endif
#if !defined(NV_MAX)
#define NV_MAX(_a,_b) ((_a) > (_b) ? (_a) : (_b))
#endif

/* NVIDIA's reserved major character device number (Linux). */
#define NV_MAJOR_DEVICE_NUMBER 195

/* most cards in a single system */
#define NV_MAX_DEVICES 32

typedef struct {
    NvU32    domain;        /* PCI domain number   */
    NvU8     bus;           /* PCI bus number      */
    NvU8     slot;          /* PCI slot number     */
    NvU8     function;      /* PCI function number */
    NvU16    vendor_id;     /* PCI vendor ID       */
    NvU16    device_id;     /* PCI device ID       */
    NvBool   valid;         /* validation flag     */
} nv_pci_info_t;

/* NOTE: using an ioctl() number > 55 will overflow! */
#define NV_IOCTL_MAGIC      'F'
#define NV_IOCTL_BASE       200
#define NV_ESC_CARD_INFO         (NV_IOCTL_BASE + 0)
#define NV_ESC_ENV_INFO          (NV_IOCTL_BASE + 2)
#define NV_ESC_ALLOC_OS_EVENT    (NV_IOCTL_BASE + 6)
#define NV_ESC_FREE_OS_EVENT     (NV_IOCTL_BASE + 7)
#define NV_ESC_STATUS_CODE       (NV_IOCTL_BASE + 9)
#define NV_ESC_CHECK_VERSION_STR (NV_IOCTL_BASE + 10)
#define NV_ESC_IOCTL_XFER_CMD    (NV_IOCTL_BASE + 11)

#if defined(NV_SUNOS)
#define NV_PLATFORM_MAX_IOCTL_SIZE  255
#elif (defined(NV_LINUX) || defined(NV_BSD) || defined(NV_VMWARE))
#define NV_PLATFORM_MAX_IOCTL_SIZE  4096
#else
#error "The maximum ioctl() argument size is undefined!"
#endif

/*
 * #define an absolute maximum used as a sanity check for the
 * NV_ESC_IOCTL_XFER_CMD ioctl() size argument.
 */
#define NV_ABSOLUTE_MAX_IOCTL_SIZE  4096

/*
 * Solaris provides no more than 8 bits for the argument size in
 * the ioctl() command encoding; make sure we don't exceed this
 * limit.
 */
#define __NV_IOWR_ASSERT(type) ((sizeof(type) <= NV_PLATFORM_MAX_IOCTL_SIZE) ? 1 : -1)
#define __NV_IOWR(nr, type) ({                                        \
    typedef char __NV_IOWR_TYPE_SIZE_ASSERT[__NV_IOWR_ASSERT(type)];  \
    _IOWR(NV_IOCTL_MAGIC, (nr), type);                                \
})

/*
 * ioctl()'s with parameter structures too large for the
 * _IOC cmd layout use the nv_ioctl_xfer_t structure
 * and the NV_ESC_IOCTL_XFER_CMD ioctl() to pass the actual
 * size and user argument pointer into the RM, which
 * will then copy it to/from kernel space in separate steps.
 */
typedef struct nv_ioctl_xfer
{
    NvU32   cmd;
    NvU32   size;
    NvP64   ptr  NV_ALIGN_BYTES(8);
} nv_ioctl_xfer_t;

typedef struct nv_ioctl_card_info
{
    NvU16         flags;               /* see below                   */
    nv_pci_info_t pci_info;            /* PCI config information      */
    NvU32         gpu_id;
    NvU16         interrupt_line;
    NvU64         reg_address    NV_ALIGN_BYTES(8);
    NvU64         reg_size       NV_ALIGN_BYTES(8);
    NvU64         fb_address     NV_ALIGN_BYTES(8);
    NvU64         fb_size        NV_ALIGN_BYTES(8);
    NvU32         minor_number;
} nv_ioctl_card_info_t;

#define NV_IOCTL_CARD_INFO_BUS_TYPE_PCI            0x0001
#define NV_IOCTL_CARD_INFO_BUS_TYPE_AGP            0x0002
#define NV_IOCTL_CARD_INFO_BUS_TYPE_PCI_EXPRESS    0x0003

#define NV_IOCTL_CARD_INFO_FLAG_PRESENT       0x0001

#define SIM_ENV_GPU       0
#define SIM_ENV_IKOS      1
#define SIM_ENV_CSIM      2

#define NV_SLI_DISABLED   0
#define NV_SLI_ENABLED    1

typedef struct nv_ioctl_env_info
{
    NvU32 pat_supported;
} nv_ioctl_env_info_t;

/* old rm api check
 *
 * this used to be used to verify client/rm interaction both ways by
 * overloading the structure passed into the NV_IOCTL_CARD_INFO ioctl.
 * This interface is deprecated and NV_IOCTL_CHECK_VERSION_STR should
 * be used instead.  We keep the structure and defines here so that RM
 * can recognize and handle old clients.
 */
typedef struct nv_ioctl_rm_api_old_version
{
    NvU32 magic;
    NvU32 major;
    NvU32 minor;
    NvU32 patch;
} nv_ioctl_rm_api_old_version_t;

#define NV_RM_API_OLD_VERSION_MAGIC_REQ              0x0197fade
#define NV_RM_API_OLD_VERSION_MAGIC_REP              0xbead2929
#define NV_RM_API_OLD_VERSION_MAGIC_LAX_REQ         (NV_RM_API_OLD_VERSION_MAGIC_REQ ^ '1')
#define NV_RM_API_OLD_VERSION_MAGIC_OVERRIDE_REQ    (NV_RM_API_OLD_VERSION_MAGIC_REQ ^ '2')
#define NV_RM_API_OLD_VERSION_MAGIC_IGNORE           0xffffffff

typedef enum {
    NV_CPU_TYPE_UNKNOWN = 0,
    NV_CPU_TYPE_ARM_A9
} nv_cpu_type_t;

/* alloc event */
typedef struct nv_ioctl_alloc_os_event
{
    NvU32 hClient;
    NvU32 hDevice;
    NvU32 hOsEvent;
    NvU32 fd;
    NvU32 Status;
} nv_ioctl_alloc_os_event_t;

/* free event */
typedef struct nv_ioctl_free_os_event
{
    NvU32 hClient;
    NvU32 hDevice;
    NvU32 fd;
    NvU32 Status;
} nv_ioctl_free_os_event_t;

#define NV_CTL_DEVICE_PCI_DOMAIN        0
#define NV_CTL_DEVICE_PCI_BUS           255
#define NV_CTL_DEVICE_PCI_SLOT          255

#define NV_PCI_MATCH_CTL_DEVICE(domain, bus, slot) \
    (((domain) == NV_CTL_DEVICE_PCI_DOMAIN) && \
     ((bus) == NV_CTL_DEVICE_PCI_BUS) && ((slot) == NV_CTL_DEVICE_PCI_SLOT))

#define NV_PCI_DEV_FMT          "%04x:%02x:%02x.%x"
#define NV_PCI_DEV_FMT_ARGS(nv) (nv)->pci_info.domain, (nv)->pci_info.bus, \
                                (nv)->pci_info.slot, (nv)->pci_info.function

/* status code */
typedef struct nv_ioctl_status_code
{
    NvU32 domain;
    NvU8  bus;
    NvU8  slot;
    NvU32 status;
} nv_ioctl_status_code_t;

/* check version string */
#define NV_RM_API_VERSION_STRING_LENGTH 64

typedef struct nv_ioctl_rm_api_version
{
    NvU32 cmd;
    NvU32 reply;
    char versionString[NV_RM_API_VERSION_STRING_LENGTH];
} nv_ioctl_rm_api_version_t;

#define NV_RM_API_VERSION_CMD_STRICT         0
#define NV_RM_API_VERSION_CMD_RELAXED       '1'
#define NV_RM_API_VERSION_CMD_OVERRIDE      '2'

#define NV_RM_API_VERSION_REPLY_UNRECOGNIZED 0
#define NV_RM_API_VERSION_REPLY_RECOGNIZED   1

#ifdef NVRM

extern const char *pNVRM_ID;

/*
 * ptr arithmetic convenience
 */

typedef union
{
    volatile NvV8 Reg008[1];
    volatile NvV16 Reg016[1];
    volatile NvV32 Reg032[1];
} nv_hwreg_t, * nv_phwreg_t;


#define NVRM_PCICFG_NUM_BARS            6
#define NVRM_PCICFG_BAR_OFFSET(i)       (0x10 + (i) * 4)
#define NVRM_PCICFG_BAR_REQTYPE_MASK    0x00000001
#define NVRM_PCICFG_BAR_REQTYPE_MEMORY  0x00000000
#define NVRM_PCICFG_BAR_MEMTYPE_MASK    0x00000006
#define NVRM_PCICFG_BAR_MEMTYPE_64BIT   0x00000004
#define NVRM_PCICFG_BAR_ADDR_MASK       0xfffffff0

#define NVRM_PCICFG_NUM_DWORDS          16

#define NV_GPU_NUM_BARS                 3
#define NV_GPU_BAR_INDEX_REGS           0
#define NV_GPU_BAR_INDEX_FB             1
#define NV_GPU_BAR_INDEX_IMEM           2

typedef struct
{
    NvU64 cpu_address;
    NvU64 bus_address;
    NvU64 strapped_size;
    NvU64 size;
    NvU32 offset;
    NvU32 *map;
    nv_phwreg_t map_u;
} nv_aperture_t;

typedef struct
{
    char *node;
    char *name;
    NvU32 *data;
} nv_parm_t;

#define NV_RM_PAGE_SHIFT    12
#define NV_RM_PAGE_SIZE     (1 << NV_RM_PAGE_SHIFT)
#define NV_RM_PAGE_MASK     (NV_RM_PAGE_SIZE - 1)

#define NV_RM_TO_OS_PAGE_SHIFT      (OS_PAGE_SHIFT - NV_RM_PAGE_SHIFT)
#define NV_RM_PAGES_PER_OS_PAGE     (1U << NV_RM_TO_OS_PAGE_SHIFT)
#define NV_RM_PAGES_TO_OS_PAGES(count) \
    ((((NvUPtr)(count)) >> NV_RM_TO_OS_PAGE_SHIFT) + \
     ((((count) & ((1 << NV_RM_TO_OS_PAGE_SHIFT) - 1)) != 0) ? 1 : 0))

#if defined(NVCPU_X86_64)
#define NV_STACK_SIZE (NV_RM_PAGE_SIZE * 3)
#else
#define NV_STACK_SIZE (NV_RM_PAGE_SIZE * 2)
#endif

typedef struct nv_stack_s
{
    NvU32 size;
    void *top;
    NvU8  stack[NV_STACK_SIZE-16] __attribute__ ((aligned(16)));
} nv_stack_t;

/*
 * this is a wrapper for unix events
 * unlike the events that will be returned to clients, this includes
 * kernel-specific data, such as file pointer, etc..
 */
typedef struct nv_event_s
{
    NvU32 hParent;
    NvU32 hObject;
    NvU32 index;
    void  *file;  /* per file-descriptor data pointer */
    NvU32 handle;
    NvU32 fd;
    struct nv_event_s *next;
} nv_event_t;

typedef struct nv_kern_mapping_s
{
    void  *addr;
    NvU64 size;
    struct nv_kern_mapping_s *next;
} nv_kern_mapping_t;

typedef struct nv_mmap_context_s
{
    NvP64 addr;
    NvU64 size;
    NvU32 process_id;
    NvU32 thread_id;
    void *file;
    void *os_priv;
    struct nv_mmap_context_s *next;
} nv_mmap_context_t;

/*
 * per device state
 */

typedef struct
{
    void  *priv;                    /* private data */
    void  *os_state;                /* os-specific device state */

    int    flags;

    /* PCI config info */
    nv_pci_info_t pci_info;
    NvU16 subsystem_id;
    NvU32 gpu_id;
    void *handle;

    NvU32 pci_cfg_space[NVRM_PCICFG_NUM_DWORDS];

    /* physical characteristics */
    nv_aperture_t bars[NV_GPU_NUM_BARS];
    nv_aperture_t *regs;
    nv_aperture_t *fb, ud;

    NvU32  interrupt_line;

    NvBool primary_vga;

    NvU32 sim_env;

    NvU32 rc_timer_enabled;

    /* list of events allocated for this device */
    nv_event_t *event_list;

    nv_kern_mapping_t *kern_mappings;

    nv_mmap_context_t *mmap_contexts;
 
    /* DMA addressable range of the device */
    NvU64 dma_addressable_start;
    NvU64 dma_addressable_limit;
} nv_state_t;

// Forward define the gpu ops structures
typedef struct gpuSession      *nvgpuSessionHandle_t;
typedef struct gpuAddressSpace *nvgpuAddressSpaceHandle_t;
typedef struct gpuChannel      *nvgpuChannelHandle_t;
typedef struct gpuObject       *nvgpuObjectHandle_t;
typedef struct gpuChannelInfo  *nvgpuChannelInfo_t;
typedef struct gpuCaps *nvgpuCaps_t;

typedef struct
{
    /* PCI config info */
    nv_pci_info_t pci_info;
    void *handle;
    nv_aperture_t bar0;
    nv_aperture_t *regs;
} nv_smu_state_t;

/*
 * flags
 */

#define NV_FLAG_OPEN                   0x0001
#define NV_FLAG_WAS_POSTED             0x0002
#define NV_FLAG_CONTROL                0x0004
#define NV_FLAG_MAP_REGS_EARLY         0x0008
#define NV_FLAG_USE_BAR0_CFG           0x0010
#define NV_FLAG_USES_MSI               0x0020
// EMPTY SLOT                          0x0040
#define NV_FLAG_PASSTHRU               0x0080
#define NV_FLAG_GVI_IN_SUSPEND         0x0100
#define NV_FLAG_GVI                    0x0200
#define NV_FLAG_GVI_INTR_EN            0x0400
#define NV_FLAG_PERSISTENT_SW_STATE    0x0800
#define NV_FLAG_IN_RECOVERY            0x1000
#define NV_FLAG_SKIP_CFG_CHECK         0x2000
#define NV_FLAG_UNBIND_LOCK            0x4000

#define NV_PM_ACPI_HIBERNATE    0x0001
#define NV_PM_ACPI_STANDBY      0x0002
#define NV_PM_ACPI_RESUME       0x0003

#define NV_PRIMARY_VGA(nv)      ((nv)->primary_vga)

#define NV_IS_GVI_DEVICE(nv) ((nv)->flags & NV_FLAG_GVI)

/*                                                                                    
 * The ACPI specification defines IDs for various ACPI video                          
 * extension events like display switch events, AC/battery                            
 * events, docking events, etc..                                                      
 * Whenever an ACPI event is received by the corresponding                            
 * event handler installed within the core NVIDIA driver, the                         
 * code can verify the event ID before processing it.                                 
 */
#define ACPI_DISPLAY_DEVICE_CHANGE_EVENT      0x80 
#define NVIF_NOTIFY_DISPLAY_DETECT           0xCB
#define NVIF_DISPLAY_DEVICE_CHANGE_EVENT     NVIF_NOTIFY_DISPLAY_DETECT 
/*                                                                                    
 * NVIDIA ACPI event IDs to be passed into the core NVIDIA                            
 * driver for various events like display switch events,                              
 * AC/battery events, docking events, etc..                                           
 */                                                                                   
#define NV_SYSTEM_ACPI_DISPLAY_SWITCH_EVENT  0x8001                                   
#define NV_SYSTEM_ACPI_BATTERY_POWER_EVENT   0x8002                                   
#define NV_SYSTEM_ACPI_DOCK_EVENT            0x8003                                   

/*
 * Status bit definitions for display switch hotkey events.
 */
#define NV_HOTKEY_STATUS_DISPLAY_ENABLE_LCD 0x01
#define NV_HOTKEY_STATUS_DISPLAY_ENABLE_CRT 0x02
#define NV_HOTKEY_STATUS_DISPLAY_ENABLE_TV  0x04
#define NV_HOTKEY_STATUS_DISPLAY_ENABLE_DFP 0x08

/*                                                                                    
 * NVIDIA ACPI sub-event IDs (event types) to be passed into                          
 * to core NVIDIA driver for ACPI events.                                             
 */                                                                                   
#define NV_SYSTEM_ACPI_EVENT_VALUE_DISPLAY_SWITCH_DEFAULT    0                        
#define NV_SYSTEM_ACPI_EVENT_VALUE_POWER_EVENT_AC            0                        
#define NV_SYSTEM_ACPI_EVENT_VALUE_POWER_EVENT_BATTERY       1                        
#define NV_SYSTEM_ACPI_EVENT_VALUE_DOCK_EVENT_UNDOCKED       0                        
#define NV_SYSTEM_ACPI_EVENT_VALUE_DOCK_EVENT_DOCKED         1                        

#define NV_ACPI_NVIF_HANDLE_PRESENT 0x01
#define NV_ACPI_DSM_HANDLE_PRESENT  0x02
#define NV_ACPI_WMMX_HANDLE_PRESENT 0x04
#define NV_ACPI_MXMI_HANDLE_PRESENT 0x08
#define NV_ACPI_MXMS_HANDLE_PRESENT 0x10

#define NV_EVAL_ACPI_METHOD_NVIF     0x01
#define NV_EVAL_ACPI_METHOD_WMMX     0x02
#define NV_EVAL_ACPI_METHOD_MXMI     0x03
#define NV_EVAL_ACPI_METHOD_MXMS     0x04

#define NV_I2C_CMD_READ              1
#define NV_I2C_CMD_WRITE             2
#define NV_I2C_CMD_SMBUS_READ        3
#define NV_I2C_CMD_SMBUS_WRITE       4
#define NV_I2C_CMD_SMBUS_QUICK_WRITE 5
#define NV_I2C_CMD_SMBUS_QUICK_READ  6

/*
** where we hide our nv_state_t * ...
*/
#define NV_SET_NV_STATE(pgpu,p) ((pgpu)->pOsHwInfo = (p))
#define NV_GET_NV_STATE(pGpu) \
    (nv_state_t *)((pGpu) ? (pGpu)->pOsHwInfo : NULL)

#define IS_DMA_ADDRESSABLE(nv, offset)                                          \
    (((offset) >= (nv)->dma_addressable_start) &&                               \
     ((offset) <= (nv)->dma_addressable_limit))

static inline NvBool IS_REG_OFFSET(nv_state_t *nv, NvU64 offset, NvU64 length)
{
    return ((offset >= nv->regs->cpu_address) &&
            ((offset + (length - 1)) >= offset) &&
            ((offset + (length - 1)) <= (nv->regs->cpu_address + (nv->regs->size - 1))));
}

static inline NvBool IS_FB_OFFSET(nv_state_t *nv, NvU64 offset, NvU64 length)
{
    return ((nv->fb) && (offset >= nv->fb->cpu_address) &&
            ((offset + (length - 1)) >= offset) &&
            ((offset + (length - 1)) <= (nv->fb->cpu_address + (nv->fb->size - 1))));
}

static inline NvBool IS_UD_OFFSET(nv_state_t *nv, NvU64 offset, NvU64 length)
{
    return ((nv->ud.cpu_address != 0) && (nv->ud.size != 0) &&
            (offset >= nv->ud.cpu_address) &&
            ((offset + (length - 1)) >= offset) &&
            ((offset + (length - 1)) <= (nv->ud.cpu_address + (nv->ud.size - 1))));
}

static inline NvBool IS_IMEM_OFFSET(nv_state_t *nv, NvU64 offset, NvU64 length)
{
    return ((nv->bars[NV_GPU_BAR_INDEX_IMEM].cpu_address != 0) &&
            (nv->bars[NV_GPU_BAR_INDEX_IMEM].size != 0) &&
            (offset >= nv->bars[NV_GPU_BAR_INDEX_IMEM].cpu_address) &&
            ((offset + (length - 1)) >= offset) &&
            ((offset + (length - 1)) <= (nv->bars[NV_GPU_BAR_INDEX_IMEM].cpu_address +
                                         (nv->bars[NV_GPU_BAR_INDEX_IMEM].size - 1))));
}

/* device name length; must be atleast 8 */

#define NV_DEVICE_NAME_LENGTH 40

#define NV_MAX_ISR_DELAY_US           20000
#define NV_MAX_ISR_DELAY_MS           (NV_MAX_ISR_DELAY_US / 1000)

#define NV_TIMERCMP(a, b, CMP)                                              \
    (((a)->tv_sec == (b)->tv_sec) ?                                         \
        ((a)->tv_usec CMP (b)->tv_usec) : ((a)->tv_sec CMP (b)->tv_sec))

#define NV_TIMERADD(a, b, result)                                           \
    {                                                                       \
        (result)->tv_sec = (a)->tv_sec + (b)->tv_sec;                       \
        (result)->tv_usec = (a)->tv_usec + (b)->tv_usec;                    \
        if ((result)->tv_usec >= 1000000)                                   \
        {                                                                   \
            ++(result)->tv_sec;                                             \
            (result)->tv_usec -= 1000000;                                   \
        }                                                                   \
    }

#define NV_TIMERSUB(a, b, result)                                           \
    {                                                                       \
        (result)->tv_sec = (a)->tv_sec - (b)->tv_sec;                       \
        (result)->tv_usec = (a)->tv_usec - (b)->tv_usec;                    \
        if ((result)->tv_usec < 0)                                          \
        {                                                                   \
          --(result)->tv_sec;                                               \
          (result)->tv_usec += 1000000;                                     \
        }                                                                   \
    }

#ifndef NV_ALIGN_UP
#define NV_ALIGN_UP(v,g) (((v) + ((g) - 1)) & ~((g) - 1))
#endif
#ifndef NV_ALIGN_DOWN
#define NV_ALIGN_DOWN(v,g) ((v) & ~((g) - 1))
#endif

/*
 * driver internal interfaces
 */

#ifndef NVWATCH

/*
 * ---------------------------------------------------------------------------
 *
 * Function prototypes for UNIX specific OS interface.
 *
 * ---------------------------------------------------------------------------
 */

/*
 * Make sure that arguments to and from the core resource manager
 * are passed and expected on the stack. define duplicated in os-interface.h
 */
#if !defined(NV_API_CALL)
#if defined(NVCPU_X86)
#if defined(__use_altstack__)
#define NV_API_CALL __attribute__((regparm(0),altstack(false)))
#else
#define NV_API_CALL __attribute__((regparm(0)))
#endif
#elif defined(NVCPU_X86_64) && defined(__use_altstack__)
#define NV_API_CALL __attribute__((altstack(false)))
#else
#define NV_API_CALL
#endif
#endif /* !defined(NV_API_CALL) */


void*      NV_API_CALL  nv_alloc_kernel_mapping  (nv_state_t *, void *, NvU64, NvU32, NvU64, void **);
RM_STATUS  NV_API_CALL  nv_free_kernel_mapping   (nv_state_t *, void *, void *, void *);
RM_STATUS  NV_API_CALL  nv_alloc_user_mapping    (nv_state_t *, void *, NvU64, NvU32, NvU64, NvU32, NvU64 *, void **);
RM_STATUS  NV_API_CALL  nv_free_user_mapping     (nv_state_t *, void *, NvU64, void *);
RM_STATUS  NV_API_CALL  nv_create_user_mapping_context (nv_state_t *, NvU64, NvU64, void **);

NvU64  NV_API_CALL  nv_get_kern_phys_address     (NvU64);
NvU64  NV_API_CALL  nv_get_user_phys_address     (NvU64);
void*  NV_API_CALL  nv_get_adapter_state         (NvU32, NvU8, NvU8);

void   NV_API_CALL  nv_set_dma_address_size      (nv_state_t *, NvU32 );

RM_STATUS  NV_API_CALL  nv_alias_pages           (nv_state_t *, NvU32, NvU32, NvU32, NvU64, NvU64 *, void **);
RM_STATUS  NV_API_CALL  nv_alloc_pages           (nv_state_t *, NvU32, NvBool, NvU32, NvBool, NvU64 *, void **);
RM_STATUS  NV_API_CALL  nv_free_pages            (nv_state_t *, NvU32, NvBool, NvU32, void *);

RM_STATUS  NV_API_CALL  nv_dma_map_pages         (nv_state_t *, NvU64, NvU64 *, void **);
RM_STATUS  NV_API_CALL  nv_dma_unmap_pages       (nv_state_t *, NvU64, NvU64 *, void **);

NvS32  NV_API_CALL  nv_start_rc_timer            (nv_state_t *);
NvS32  NV_API_CALL  nv_stop_rc_timer             (nv_state_t *);

void   NV_API_CALL  nv_post_event                (nv_state_t *, nv_event_t *, NvU32, NvU32, NvBool);
NvS32  NV_API_CALL  nv_get_event                 (nv_state_t *, void *, nv_event_t *, NvU32 *);

NvS32  NV_API_CALL  nv_no_incoherent_mappings    (void);

void   NV_API_CALL  nv_verify_pci_config         (nv_state_t *, BOOL);

void*  NV_API_CALL  nv_i2c_add_adapter           (nv_state_t *, NvU32);
BOOL   NV_API_CALL  nv_i2c_del_adapter           (nv_state_t *, void *);

void   NV_API_CALL  nv_acpi_methods_init         (NvU32 *);
void   NV_API_CALL  nv_acpi_methods_uninit       (void);

RM_STATUS  NV_API_CALL  nv_acpi_method           (NvU32, NvU32, NvU32, void *, NvU16, NvU32 *, void *, NvU16 *);
RM_STATUS  NV_API_CALL  nv_acpi_dsm_method       (nv_state_t *, NvU8 *, NvU32, NvU32, void *, NvU16, NvU32 *, void *, NvU16 *);
RM_STATUS  NV_API_CALL  nv_acpi_ddc_method       (nv_state_t *, void *, NvU32 *);
RM_STATUS  NV_API_CALL  nv_acpi_dod_method       (nv_state_t *, NvU32 *, NvU32 *);
void*      NV_API_CALL  nv_get_smu_state         (void);
RM_STATUS  NV_API_CALL  nv_acpi_rom_method       (nv_state_t *, NvU32 *, NvU32 *);
RM_STATUS  NV_API_CALL  nv_log_error             (nv_state_t *, NvU32, const char *, va_list);

#if defined(NV_MOBILE_DGPU)
RM_STATUS  NV_API_CALL  nv_nvmap_create_client   (void);
void       NV_API_CALL  nv_nvmap_destroy_client  (void);
void       NV_API_CALL  nv_nvmap_free_handle_id  (NvU32);
RM_STATUS  NV_API_CALL  nv_nvmap_dup_handle_id   (NvU32 *, NvU32);
RM_STATUS  NV_API_CALL  nv_nvmap_get_page_list_info (NvU32, NvU32 *, NvU32 *, NvU32 *, BOOL *, NvU32 *);
RM_STATUS  NV_API_CALL  nv_nvmap_get_page_list   (nv_state_t *, void *, NvU64, NvU64 *, void **, NvU32);
RM_STATUS  NV_API_CALL  nv_nvmap_release_pages   (nv_state_t *, NvU64, NvU64 *, void *, NvU32);
#endif
RM_STATUS  NV_API_CALL  nv_alloc_os_descriptor_handle (nv_state_t *, NvS32, void *, NvU64, NvU32 *);
NvU64      NV_API_CALL  nv_get_dma_start_address (nv_state_t *);
void       NV_API_CALL  nv_pci_trigger_recovery  (nv_state_t *);
RM_STATUS  NV_API_CALL  nv_set_primary_vga_status(nv_state_t *);

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
NvBool     NV_API_CALL  nv_is_virtualized_system  (nv_stack_t *);
#endif

/*
 * ---------------------------------------------------------------------------
 *
 * Function prototypes for Resource Manager interface.
 *
 * ---------------------------------------------------------------------------
 */

BOOL       NV_API_CALL  rm_init_rm               (nv_stack_t *);
BOOL       NV_API_CALL  rm_shutdown_rm           (nv_stack_t *);
BOOL       NV_API_CALL  rm_init_private_state    (nv_stack_t *, nv_state_t *);
BOOL       NV_API_CALL  rm_free_private_state    (nv_stack_t *, nv_state_t *);
BOOL       NV_API_CALL  rm_init_adapter          (nv_stack_t *, nv_state_t *);
BOOL       NV_API_CALL  rm_disable_adapter       (nv_stack_t *, nv_state_t *);
BOOL       NV_API_CALL  rm_shutdown_adapter      (nv_stack_t *, nv_state_t *);
RM_STATUS  NV_API_CALL  rm_extract_mmap_context  (nv_stack_t *, nv_state_t *, NvP64, NvU64, void **);
void       NV_API_CALL  rm_purge_mmap_contexts   (nv_stack_t *, nv_state_t *, void *);
RM_STATUS  NV_API_CALL  rm_validate_mmap_request (nv_stack_t *, nv_state_t *, void *, NvU64, NvU64, NvU32 *, void **, NvU64 *);
RM_STATUS  NV_API_CALL  rm_acquire_api_lock      (nv_stack_t *);
RM_STATUS  NV_API_CALL  rm_release_api_lock      (nv_stack_t *);
RM_STATUS  NV_API_CALL  rm_ioctl                 (nv_stack_t *, nv_state_t *, void *, NvU32, void *, NvU32);
BOOL       NV_API_CALL  rm_isr                   (nv_stack_t *, nv_state_t *, NvU32 *);
void       NV_API_CALL  rm_isr_bh                (nv_stack_t *, nv_state_t *);
RM_STATUS  NV_API_CALL  rm_power_management      (nv_stack_t *, nv_state_t *, NvU32, NvU32);
RM_STATUS  NV_API_CALL  rm_save_low_res_mode     (nv_stack_t *, nv_state_t *);
RM_STATUS  NV_API_CALL  rm_get_vbios_version     (nv_stack_t *, nv_state_t *, NvU32 *, NvU32 *, NvU32 *, NvU32 *, NvU32 *);
RM_STATUS  NV_API_CALL  rm_get_gpu_uuid          (nv_stack_t *, nv_state_t *, NvU8 **, NvU32 *);
RM_STATUS  NV_API_CALL  rm_get_gpu_uuid_raw      (nv_stack_t *, nv_state_t *, NvU8 **, NvU32 *);
void       NV_API_CALL  rm_free_unused_clients   (nv_stack_t *, nv_state_t *, void *);
void       NV_API_CALL  rm_unbind_lock           (nv_stack_t *, nv_state_t *);

RM_STATUS  NV_API_CALL  rm_read_registry_dword   (nv_stack_t *, nv_state_t *, NvU8 *, NvU8 *, NvU32 *);
RM_STATUS  NV_API_CALL  rm_write_registry_dword  (nv_stack_t *, nv_state_t *, NvU8 *, NvU8 *, NvU32);
RM_STATUS  NV_API_CALL  rm_read_registry_binary  (nv_stack_t *, nv_state_t *, NvU8 *, NvU8 *, NvU8 *, NvU32 *);
RM_STATUS  NV_API_CALL  rm_write_registry_binary (nv_stack_t *, nv_state_t *, NvU8 *, NvU8 *, NvU8 *, NvU32);
RM_STATUS  NV_API_CALL  rm_write_registry_string (nv_stack_t *, nv_state_t *, NvU8 *, NvU8 *, const char *, NvU32);

RM_STATUS  NV_API_CALL  rm_run_rc_callback       (nv_stack_t *, nv_state_t *);
void       NV_API_CALL  rm_execute_work_item     (nv_stack_t *, void *);
RM_STATUS  NV_API_CALL  rm_get_device_name       (nv_stack_t *, nv_state_t *, NvU16, NvU16, NvU16, NvU32, NvU8 *);

NvU64      NV_API_CALL  nv_rdtsc                 (void);

void       NV_API_CALL  rm_register_compatible_ioctls   (nv_stack_t *);
void       NV_API_CALL  rm_unregister_compatible_ioctls (nv_stack_t *);

BOOL       NV_API_CALL  rm_is_legacy_device      (nv_stack_t *, NvU16, BOOL);
BOOL       NV_API_CALL  rm_is_legacy_arch        (NvU32, NvU32);
RM_STATUS  NV_API_CALL  rm_is_supported_device   (nv_stack_t *, nv_state_t *, NvU32 *, NvU32 *);


void       NV_API_CALL  rm_check_pci_config_space (nv_stack_t *, nv_state_t *nv, BOOL, BOOL, BOOL);

RM_STATUS  NV_API_CALL  rm_i2c_remove_adapters    (nv_stack_t *, nv_state_t *);
NvBool     NV_API_CALL  rm_i2c_is_smbus_capable   (nv_stack_t *, nv_state_t *, void *);
RM_STATUS  NV_API_CALL  rm_i2c_transfer           (nv_stack_t *, nv_state_t *, void *, NvU8, NvU8, NvU8, NvU32, NvU8 *);

RM_STATUS  NV_API_CALL  rm_perform_version_check  (nv_stack_t *, void *, NvU32);

RM_STATUS  NV_API_CALL  rm_system_event           (nv_stack_t *, NvU32, NvU32);
RM_STATUS  NV_API_CALL  rm_init_smu               (nv_stack_t *, nv_smu_state_t *);
RM_STATUS  NV_API_CALL  rm_shutdown_smu           (nv_stack_t *, nv_smu_state_t *);
RM_STATUS  NV_API_CALL  rm_suspend_smu            (nv_stack_t *);
RM_STATUS  NV_API_CALL  rm_resume_smu             (nv_stack_t *);

void       NV_API_CALL  rm_disable_gpu_state_persistence    (nv_stack_t *sp, nv_state_t *);
RM_STATUS  NV_API_CALL  rm_p2p_init_mapping       (nv_stack_t *, NvU64, NvU64 *, NvU64 *, NvU64 *, NvU64 *, NvU64, NvU64, NvU64, NvU64, void (*)(void *), void *);
RM_STATUS  NV_API_CALL  rm_p2p_destroy_mapping    (nv_stack_t *, NvU64);
RM_STATUS  NV_API_CALL  rm_p2p_get_pages          (nv_stack_t *, NvU64, NvU32, NvU64, NvU64, NvU64 **, NvU32 **, NvU32 **, NvU32 *, void *, void (*)(void *), void *);
RM_STATUS  NV_API_CALL  rm_p2p_put_pages          (nv_stack_t *, NvU64, NvU32, NvU64, void *);
RM_STATUS  NV_API_CALL  rm_get_cpu_type           (nv_stack_t *, nv_cpu_type_t *);
RM_STATUS  NV_API_CALL  rm_get_gpu_debug_data     (nv_stack_t *, nv_state_t *, void *, NvU32 *);

RM_STATUS  NV_API_CALL  rm_gpu_ops_create_session (nv_stack_t *, nvgpuSessionHandle_t *);
RM_STATUS  NV_API_CALL  rm_gpu_ops_destroy_session (nv_stack_t *, nvgpuSessionHandle_t);
RM_STATUS  NV_API_CALL  rm_gpu_ops_address_space_create(nv_stack_t *, nvgpuSessionHandle_t, unsigned long long, unsigned long long, nvgpuAddressSpaceHandle_t *);
RM_STATUS  NV_API_CALL  rm_gpu_ops_address_space_create_mirrored(nv_stack_t *, nvgpuSessionHandle_t, unsigned long long, unsigned long long, nvgpuAddressSpaceHandle_t *);
RM_STATUS  NV_API_CALL  rm_gpu_ops_address_space_destroy(nv_stack_t *, nvgpuAddressSpaceHandle_t);
RM_STATUS  NV_API_CALL  rm_gpu_ops_memory_alloc_fb(nv_stack_t *, nvgpuAddressSpaceHandle_t, NvLength, NvU64 *);
RM_STATUS  NV_API_CALL  rm_gpu_ops_memory_alloc_sys(nv_stack_t *, nvgpuAddressSpaceHandle_t, NvLength, NvU64 *);
RM_STATUS  NV_API_CALL  rm_gpu_ops_memory_cpu_map(nv_stack_t *, nvgpuAddressSpaceHandle_t, NvU64, NvLength, void **);
RM_STATUS  NV_API_CALL  rm_gpu_ops_memory_cpu_ummap(nv_stack_t *, nvgpuAddressSpaceHandle_t, void*);
RM_STATUS  NV_API_CALL  rm_gpu_ops_channel_allocate(nv_stack_t *, nvgpuAddressSpaceHandle_t, nvgpuChannelHandle_t *, nvgpuChannelInfo_t);
RM_STATUS  NV_API_CALL  rm_gpu_ops_channel_destroy(nv_stack_t *, nvgpuChannelHandle_t);
const char*  NV_API_CALL  rm_gpu_ops_channel_translate_error(nv_stack_t *, NvU32);
RM_STATUS  NV_API_CALL  rm_gpu_ops_copy_engine_allocate(nv_stack_t *, nvgpuChannelHandle_t, NvU32, NvU32*, nvgpuObjectHandle_t *);
RM_STATUS  NV_API_CALL rm_gpu_ops_memory_free(nv_stack_t *, nvgpuAddressSpaceHandle_t, NvU64);
RM_STATUS  NV_API_CALL rm_gpu_ops_query_caps(nv_stack_t *, nvgpuAddressSpaceHandle_t, nvgpuCaps_t);
RM_STATUS  NV_API_CALL rm_gpu_ops_get_attached_uuids(nv_stack_t *, NvU8 *pUuidList, unsigned *numGpus);
RM_STATUS  NV_API_CALL rm_gpu_ops_get_gpu_arch(nv_stack_t *, NvU8 *pUuid, unsigned uuidLength, NvU32 *pGpuArch);
RM_STATUS  NV_API_CALL rm_gpu_ops_get_uvm_priv_region(NvU64 *pPrivRegionStart, NvU64 *pPrivRegionLength);
RM_STATUS  NV_API_CALL rm_gpu_ops_service_device_interrupts_rm(nv_stack_t *, nvgpuChannelHandle_t);
RM_STATUS  NV_API_CALL rm_gpu_ops_check_ecc_error_slowpath(nv_stack_t *, nvgpuChannelHandle_t, NvBool *);
RM_STATUS  NV_API_CALL rm_gpu_ops_kill_channel(nv_stack_t *, nvgpuChannelHandle_t);

#endif /* NVWATCH */

#endif /* NVRM */

static inline int nv_count_bits(NvU64 word)
{
    NvU64 bits;

    bits = (word & 0x5555555555555555ULL) + ((word >>  1) & 0x5555555555555555ULL);
    bits = (bits & 0x3333333333333333ULL) + ((bits >>  2) & 0x3333333333333333ULL);
    bits = (bits & 0x0f0f0f0f0f0f0f0fULL) + ((bits >>  4) & 0x0f0f0f0f0f0f0f0fULL);
    bits = (bits & 0x00ff00ff00ff00ffULL) + ((bits >>  8) & 0x00ff00ff00ff00ffULL);
    bits = (bits & 0x0000ffff0000ffffULL) + ((bits >> 16) & 0x0000ffff0000ffffULL);
    bits = (bits & 0x00000000ffffffffULL) + ((bits >> 32) & 0x00000000ffffffffULL);

    return (int)(bits);
}

#endif

````
### File: `Makefile`

````
#
# This Makefile was automatically generated; do not edit.
# Generated on 'swio-display-x64-rhel04-01' on Wed Dec 11 14:04:24 PST 2019.
#

#
# KBUILD Makefile for the NVIDIA Linux kernel module.
#
# The motivation for replacing the original Makefile is the hope that this
# version will simplify the build and installation process. In the past,
# many architectural and cosmetic changes to the Linux kernel have made it
# difficult to maintain compatibility or required duplication of logic.
#
# Linux 2.6 introduces numerous such changes, many of which impact modules.
# Relying on KBUILD, some aspects of the build system otherwise difficult
# to support (for example, module versioning) are abstracted away and dealt
# with elsewhere, making life significantly easier here.
#
# The new approach currently has its own share of problems, some of which
# are architectural difficulties with KBUILD, others minor annoyances. For
# this reason, an improved version of the NVIDIA Makefile is available to
# those experiencing difficulties.
#
# kbuild Makefile originally developed by:
#
# Alistair J Strachan (alistair@devzero.co.uk) (first pass, enhancements)
# Christian Zander (zander@mail.minion.de) (enhancements)
#

#
# The NVIDIA kernel module base name.
#

MODULE_BASENAME := nvidia

# 
# This suffix is used to construct the name of the NVIDIA kernel module
# in case of multiple kernel module builds. This suffix can either take the 
# numeric value 0-7 or the string "frontend". For normal NVIDIA kernel module 
# builds, this variable is empty and hence the module name is identical to 
# the base names.
#

NV_MODULE_SUFFIX ?=

#
# The NVIDIA kernel module name and static file names. In case of multiple 
# NVIDIA kernel module builds, $(NV_MODULE_SUFFIX) is appended to the 
# module basename to construct the module name of the concerned module. 
# KBUILD will go ahead and append ".o" or ".ko" to form the module file name. 
#

ifeq ($(NV_MODULE_SUFFIX),frontend)
 MODULE_NAME := $(MODULE_BASENAME)-$(NV_MODULE_SUFFIX)
else
 MODULE_NAME := $(MODULE_BASENAME)$(NV_MODULE_SUFFIX)
endif
VERSION_HEADER := nv_compiler.h

#
# List of object files to link into NVIDIA kernel module; this list
# is assigned depending on the value of $(NV_MODULE_SUFFIX) being passed.
# Make sure KBUILD understands that we want a module.
#

CORE_OBJS-$(CONFIG_X86_32)	+= nv-kernel-i386.o
CORE_OBJS-$(CONFIG_X86_64)	+= nv-kernel-amd64.o
CORE_OBJS-$(CONFIG_ARM)		+= nv-kernel-armhf.o

CORE_OBJS := nv-kernel.o

ifdef NV_BUILD_MODULE_INSTANCES
 ifeq ($(NV_MODULE_SUFFIX),frontend)
 MODULE_GLUE_OBJS := $(patsubst %.c,%.o,nv-frontend.c)
 $(MODULE_NAME)-objs := $(MODULE_GLUE_OBJS)
 else
 MODULE_GLUE_OBJS := $(patsubst %.c,%.o, nv.c nv-acpi.c nv-chrdev.c nv-cray.c nv-dma.c nv-drm.c nv-gvi.c nv-i2c.c nv-mempool.c nv-mmap.c nv-p2p.c nv-pat.c nv-procfs.c nv-usermap.c nv-vm.c nv-vtophys.c os-interface.c os-mlock.c os-pci.c os-registry.c os-smp.c os-usermap.c nv_uvm_interface.c)
 $(MODULE_NAME)-objs := $(CORE_OBJS) $(MODULE_GLUE_OBJS)
 endif
else
 MODULE_GLUE_OBJS := $(patsubst %.c,%.o, nv.c nv-acpi.c nv-chrdev.c nv-cray.c nv-dma.c nv-drm.c nv-gvi.c nv-i2c.c nv-mempool.c nv-mmap.c nv-p2p.c nv-pat.c nv-procfs.c nv-usermap.c nv-vm.c nv-vtophys.c os-interface.c os-mlock.c os-pci.c os-registry.c os-smp.c os-usermap.c nv_uvm_interface.c) $(patsubst %.c,%.o,nv-frontend.c)
 $(MODULE_NAME)-objs := $(CORE_OBJS) $(MODULE_GLUE_OBJS)
endif

#
# List of targets to build in case of multiple NVIDIA kernel module builds. 
# The actual target is constructed by prefixing nvidia/nvidia- to every
# item in the list $(BUILD_MODULES_LIST)/$(BUILD_MODULE_FRONTEND).
#

ifdef NV_BUILD_MODULE_INSTANCES
 BUILD_MODULES_LIST := $(shell seq 0 `expr $(NV_BUILD_MODULE_INSTANCES) - 1`)
 BUILD_MODULE_FRONTEND := frontend
endif

COMPILE_TESTS = \
	remap_pfn_range \
	vmap \
	set_pages_uc \
	set_memory_uc \
	set_memory_array_uc \
	change_page_attr \
	i2c_adapter \
	pci_get_class \
	pm_message_t \
	irq_handler_t \
	pci_choose_state \
	vm_insert_page \
	acpi_device_ops \
	acpi_op_remove \
	acpi_device_id \
	acquire_console_sem \
	console_lock \
	kmem_cache_create \
	outer_flush_all \
	on_each_cpu \
	smp_call_function \
	nvmap_support \
	acpi_evaluate_integer \
	ioremap_cache \
	ioremap_wc \
	proc_dir_entry \
	INIT_WORK \
	MSRQ \
	MSRQ_2ARGS \
	acpi_walk_namespace \
	scatterlist \
	pci_domain_nr \
	pci_dma_mapping_error \
	file_operations \
	sg_alloc_table \
	sg_init_table \
	pci_get_domain_bus_and_slot \
	get_num_physpages \
	efi_enabled \
	dom0_kernel_present \
	drm_available \
	proc_create_data \
	pde_data \
	PDE_DATA \
	proc_remove \
	sg_table \
	pm_vt_switch_required \
	pci_save_state \
	file_inode \
	drm_pci_set_busid \
	write_cr4 \
	for_each_online_node \
	node_end_pfn \
	get_user_pages \
	get_user_pages_remote \
	register_cpu_notifier \
	cpuhp_setup_state \
	vm_fault_present \
	vm_fault_has_address \
	drm_driver_unload_has_int_return_type \
	drm_pci_init \
	drm_legacy_pci_init \
	timer_setup \
	do_gettimeofday \
	drm_gem_object_put_unlocked \
	drm_driver_legacy_feature_bit_present \
	drm_driver_prime_flag_present \
	drm_driver_has_legacy_dev_list \
	drm_gem_object_get \
	proc_ops \
	timeval \
	vmalloc_has_pgprot_t_arg \
	mm_has_mmap_lock \
	vga_tryget \
	drm_driver_has_gem_free_object \
	drm_prime_pages_to_sg_has_drm_device_arg \
	drm_driver_has_gem_prime_callbacks \
	drm_device_has_pdev \
	acpi_bus_get_device \
	vma_flags_set_word \
	vm_flags_set \
	drm_driver_has_date \

#
# CFLAGS dependent on the type of builds (e.g. single/muliple module, debug)
#

ifdef NV_BUILD_MODULE_INSTANCES
 ccflags-y += -DNV_BUILD_MODULE_INSTANCES=1
 ifneq ($(NV_MODULE_SUFFIX),frontend)
 ccflags-y += -DNV_MODULE_INSTANCE=$(NV_MODULE_SUFFIX)
 endif
else
 ccflags-y += -DNV_MODULE_INSTANCE=0
 ccflags-y += -DNV_BUILD_MODULE_INSTANCES=0
endif

ccflags-y += -UDEBUG -U_DEBUG -DNDEBUG

#
# Include common definitions; we rely on the definition of the source path to
# find the file; set to a reasonable default if unset (e.g. for top-level
# passes). The source path is also used in the common file.
#

src ?= .
include $(src)/nvidia-modules-common.mk

#
# Generate multiple targets at runtime depending on the items present in
# the lists $(BUILD_MODULES_LIST) and $(BUILD_MODULE_FRONTEND) for multiple
# NVIDIA kernel module builds.
#
# For normal builds, generate the target $(MODULE_BASENAME).ko.
#
# Multiple-RM builds require GNU Make v3.81 or later, due to a bug in earlier
# versions of GNU Make that prevents the use of $(eval) within a $(foreach):
#
# http://savannah.gnu.org/bugs/?func=detailitem&item_id=1517
#

$(foreach obj_file, $(BUILD_MODULES_LIST), $(eval $(call BUILD_MODULE_RULE,$(MODULE_BASENAME)$(obj_file).ko,$(obj_file),$(MODULE_BASENAME)-$(BUILD_MODULE_FRONTEND).ko)))
$(eval $(call BUILD_MODULE_RULE,$(MODULE_BASENAME)-$(BUILD_MODULE_FRONTEND).ko,$(BUILD_MODULE_FRONTEND),))
$(eval $(call BUILD_MODULE_RULE,$(MODULE_BASENAME).ko,,))

# The blob is rejected by objtool from Linux 6.15 or later.
$(MODULE_NAME).o: override objtool-enabled =

#
# Add dependencies for the generated targets, depending on whether we are
# building multiple RM instances or a single RM.
#

ifdef NV_BUILD_MODULE_INSTANCES
 NV_MODULE_TARGET_DEPS := $(addsuffix .ko,$(addprefix $(MODULE_BASENAME),$(BUILD_MODULES_LIST) -$(BUILD_MODULE_FRONTEND)))
else
 NV_MODULE_TARGET_DEPS := $(MODULE_OBJECT)
endif

module: $(NV_MODULE_TARGET_DEPS)

````
### File: `nvidia-modules-common.mk`

````mk
#
# This Makefile was automatically generated; do not edit.
# Generated on 'swio-display-x64-rhel04-01' on Wed Dec 11 14:04:24 PST 2019.
#

#
# KBUILD common Makefile fragment for NVIDIA Linux kernel modules.
#
# This file contains common Makefile rules and definitions which are shared
# between the build systems for various Linux kernel modules included as part
# of the NVIDIA Linux driver.
#
# kbuild Makefile originally developed by:
#
# Alistair J Strachan (alistair@devzero.co.uk) (first pass, enhancements)
# Christian Zander (zander@mail.minion.de) (enhancements
#

# avoid ld.gold, see #626279
LD=ld.bfd

.PHONY: all install suser-sanity-check rmmod-sanity-check build-sanity-checks \
module module-sign module-install package-install clean print-module-filename \
conftest-compile-test

ifeq ($(KERNELRELEASE),)
# Begin of Makefile section

modules: module
all: install
install: package-install

# End of Makefile section
endif

#
# The precompiled kernel module build process requires a separation of the
# closed source and open source object files.
#

KERNEL_GLUE_NAME := nv-linux$(NV_MODULE_SUFFIX).o
KERNEL_GLUE_OBJS := $(MODULE_GLUE_OBJS) $(MODULE_NAME).mod.o

obj-m := $(MODULE_NAME).o
#
# Include local source directory in $(CC)'s include path and set disable any
# warning types that are of little interest to us.
#

ccflags-y += -I$(src)
ccflags-y += -Wall -MD $(DEFINES) $(INCLUDES) -Wno-cast-qual -Wno-error

#
# Output directory for the build; default to the source directory if not set.
# The source directory should be set by the including Makefile, but set it
# to a reasonable default here, just in case.
#

src ?= .
obj ?= $(src)

ifeq ($(KERNELRELEASE),)
# Begin of Makefile section

#
# Determine location of the Linux kernel source tree. Allow users to override
# the default (i.e. automatically determined) kernel source location with the
# SYSSRC directive; this new directive replaces NVIDIA's SYSINCLUDE.
#

KERNEL_UNAME ?= $(shell uname -r)
KERNEL_MODLIB := /lib/modules/$(KERNEL_UNAME)

ifdef SYSSRC
 KERNEL_SOURCES := $(SYSSRC)
 KERNEL_HEADERS := $(KERNEL_SOURCES)/include
else
 KERNEL_SOURCES := $(shell test -d $(KERNEL_MODLIB)/source && echo $(KERNEL_MODLIB)/source || echo $(KERNEL_MODLIB)/build)
 KERNEL_HEADERS := $(KERNEL_SOURCES)/include
endif

KERNEL_OUTPUT := $(KERNEL_SOURCES)
KBUILD_PARAMS :=

ifdef SYSOUT
 ifneq ($(SYSOUT), $(KERNEL_SOURCES))
 KERNEL_OUTPUT := $(SYSOUT)
 KBUILD_PARAMS := KBUILD_OUTPUT=$(KERNEL_OUTPUT)
 endif
else
 ifeq ($(KERNEL_SOURCES), $(KERNEL_MODLIB)/source)
 KERNEL_OUTPUT := $(KERNEL_MODLIB)/build
 KBUILD_PARAMS := KBUILD_OUTPUT=$(KERNEL_OUTPUT)
 endif
endif

KBUILD_PARAMS	+= KERNEL_SOURCES=$(KERNEL_SOURCES) KERNEL_OUTPUT=$(KERNEL_OUTPUT)

# End of Makefile section
endif

CC ?= cc
HOST_CC ?= $(CC)
LD ?= ld

ifndef ARCH
 ARCH := $(shell uname -m | sed -e 's/i.86/i386/' \
 -e 's/armv[0-7]\w\+/arm/' \
 -e 's/armv8l/arm/' \
 -e 's/aarch64/arm64/' \
 -e 's/ppc64le/powerpc/' \
 )
endif

CONFTEST := /bin/sh $(src)/conftest.sh "$(strip $(CC))" "$(strip $(HOST_CC))" $(ARCH) $(KERNEL_SOURCES) $(KERNEL_OUTPUT)

MODULE_ROOT := /lib/modules/$(KERNEL_UNAME)/kernel/drivers

#
# Sets any internal variables left unset by KBUILD (e.g. this happens during
# a top-level run).
#

TOPDIR ?= $(KERNEL_SOURCES)

#
# Linux 2.6 uses the .ko module extension.
#

MODULE_OBJECT := $(MODULE_NAME).ko

ifneq ($(KERNELRELEASE),)
# Begin of Kbuild section

#
# NVIDIA specific CFLAGS and #define's.
#

EXTRA_CFLAGS += -D__KERNEL__ -DMODULE -DNVRM -DNV_VERSION_STRING=\"340.108\" -Wno-unused-function -Wuninitialized -fno-strict-aliasing -mno-red-zone -mcmodel=kernel -DNV_UVM_ENABLE -D__linux__ -DNV_DEV_NAME=\"$(MODULE_NAME)\"

EXTRA_CFLAGS	+= -DNV_KERNEL_INTERFACE_LAYER

#
# Detect SGI UV systems and apply system-specific optimizations.
#
ccflags-y += $(EXTRA_CFLAGS)
ifneq ($(wildcard /proc/sgi_uv),)
 ccflags-y += -DNV_CONFIG_X86_UV
endif

#
# Command for signing kernel modules
#

MOD_SIGN_CMD ?= $(KERNEL_SOURCES)/scripts/sign-file

#
# Miscellaneous NVIDIA kernel module build support targets. They are needed
# to satisfy KBUILD requirements and to support NVIDIA specifics.
#

#
# Command to create a symbolic link, explicitly resolving the symlink target
# to an absolute path to abstract away the difference between Linux < 6.13,
# where the CWD is the Linux kernel source tree for Kbuild extmod builds, and
# Linux >= 6.13, where the CWD is the external module source tree.
#
# This is used to create the nv*-kernel.o -> nv*-kernel.o_binary symlinks for
# kernel modules which use precompiled binary object files.
#

quiet_cmd_symlink = SYMLINK $@
 cmd_symlink = ln -sf $(abspath $<) $@

ifneq (,$(CORE_OBJS))
$(obj)/$(CORE_OBJS): $(src)/$(CORE_OBJS-y)_binary
	$(call if_changed,symlink)
endif

$(obj)/$(VERSION_HEADER):
	$(NVQ)echo \#define NV_COMPILER \"`$(CC) -v 2>&1 | tail -n 1`\" > $@

.PHONY: conftest-verbose
conftest-verbose:
	uname -a
	@echo 'CONFTEST=$(CONFTEST)'
	@echo 'CONFTEST_CFLAGS=$(CONFTEST_CFLAGS)'
	@echo 'KBUILD_CFLAGS=$(KBUILD_CFLAGS)'
	@echo 'LINUXINCLUDE=$(LINUXINCLUDE)'
	@echo 'LDFLAGS=$(LDFLAGS)'
	@echo 'ARCH=$(ARCH)'

CONFTEST_COMPILE_TEST_HEADERS := $(obj)/conftest/macros.h \
$(obj)/conftest/functions.h $(obj)/conftest/symbols.h $(obj)/conftest/types.h \
$(obj)/conftest/generic.h
CONFTEST_COMPILE_TEST_HEADERS += $(obj)/conftest/headers.h

CONFTEST_HEADERS := $(obj)/conftest.h $(CONFTEST_COMPILE_TEST_HEADERS) \
$(obj)/conftest/patches.h

$(obj)/conftest.h $(CONFTEST_COMPILE_TEST_HEADERS): conftest-compile-test
	@echo " CONFTEST $(notdir $@):"
	@cat $@

conftest-compile-test: $(src)/conftest.sh conftest-verbose
	@echo " CONFTEST: compile_tests"
	$(NVQ)if ! $(CONFTEST) compile_tests $(COMPILE_TESTS); then exit 1; fi

$(obj)/conftest/patches.h: $(src)/conftest.sh conftest-verbose
	@echo " CONFTEST: patch_check"
	$(NVQ)if ! $(CONFTEST) patch_check; then exit 1; fi
	@echo " CONFTEST $(notdir $@):"
	@cat $@

MODULE_GLUE_TARGETS = $(addprefix $(obj)/,$(MODULE_GLUE_OBJS))

$(MODULE_GLUE_TARGETS): build-sanity-checks
$(MODULE_GLUE_TARGETS): $(CONFTEST_HEADERS)

$(obj)/nv.o: $(obj)/$(VERSION_HEADER)

# End of Kbuild section
endif

ifeq ($(KERNELRELEASE),)
# Begin of Makefile section

#
# KBUILD build parameters.
#

ifndef NV_VERBOSE
 ifneq ($(strip $(QUIET)),1)
 NV_VERBOSE=1
 else
 NV_VERBOSE=0
 endif
endif

KBUILD_PARAMS += KBUILD_VERBOSE=$(NV_VERBOSE)
KBUILD_PARAMS += -C $(KERNEL_SOURCES) M=$(PWD)
KBUILD_PARAMS += ARCH=$(ARCH)

# End of Makefile section
endif

#
# NVIDIA sanity checks.
#

suser-sanity-check:
	$(NVQ)$(CONFTEST) suser_sanity_check

rmmod-sanity-check:
	$(NVQ)$(CONFTEST) rmmod_sanity_check

ifneq ($(KERNELRELEASE),)
# Begin of Kbuild section

BUILD_SANITY_CHECKS = \
	cc_version_check \
	rivafb_sanity_check \
	nvidiafb_sanity_check \
	dom0_sanity_check \
	xen_sanity_check \
	preempt_rt_sanity_check

SKIP_SANITY_CHECKS	 =
SKIP_SANITY_CHECKS	+= cc_version_check

build-sanity-checks: conftest-verbose
	$(NVQ)for SANITY_CHECK in $(filter-out $(SKIP_SANITY_CHECKS),$(BUILD_SANITY_CHECKS)); do \
	 echo " CONFTEST: $$SANITY_CHECK"; \
	 if ! $(CONFTEST) $$SANITY_CHECK full_output; then \
	 exit 1; \
	 fi; \
	done

# End of Kbuild section
endif

ifeq ($(KERNELRELEASE),)
# Begin of Makefile section

#
# BUILD_MODULE_RULE generates rules for building individual module targets.
#
# $(1) is the name of the module to build e.g. nvidia.ko, nvidia[0-7].ko,
# nvidia-frontend.ko, or nvidia-uvm.ko
# $(2) is the input to NV_MODULE_SUFFIX corresponding to a particular 
# module name.
# $(3) any additional prerequisites
#
# The caller is responsible for ensuring that any desired modules are
# added as dependencies of the "module" target, which builds the NVIDIA
# kernel module(s) using Linux KBUILD, and is used by the "package-install"
# target below.
#

define BUILD_MODULE_RULE
 $(1): $(3)
	@echo "NVIDIA: calling KBUILD..."
	$$(NVQ)$$(MAKE) NV_MODULE_SUFFIX=$$(strip $(2)) $$(KBUILD_PARAMS) modules
	@echo "NVIDIA: left KBUILD."
	$$(NVQ)if ! [ -f $(1) ]; then \
	 echo "$(1) failed to build!"; \
	 exit 1; \
	elif [ -f split-object-file.sh ]; then \
	 /bin/sh split-object-file.sh $(1); \
	fi
endef


#
# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA
# kernel module case only the specified module is built and signed.
#

module-sign: $(MODULE_OBJECT)
	$(NVQ)if [ -z "$(MODSECKEY)" ] || [ -z "$(MODPUBKEY)" ]; then \
	 echo "ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!"; \
	 exit 1; \
	elif ! [ -f "$(MODSECKEY)" ]; then \
	 echo "ERROR: cant find MODSECKEY \"$(MODSECKEY)\""; \
	 exit 1; \
	elif ! [ -f "$(MODPUBKEY)" ]; then \
	 echo "ERROR: can't find MODPUBKEY \"$(MODPUBKEY)\""; \
	 exit 1; \
	elif ! [ -x "$(MOD_SIGN_CMD)" ]; then \
	 echo "ERROR: \"$(MOD_SIGN_CMD)\" not executable!"; \
	 exit 1; \
	fi
	HASH=$(CONFIG_MODULE_SIG_HASH); \
 if [ -z "$$HASH" ]; then \
	 HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\"//g); \
	fi; \
	if [ $$? -eq 0 ] && [ -n $$HASH ]; then \
	 "$(MOD_SIGN_CMD)" $$HASH "$(MODSECKEY)" "$(MODPUBKEY)" \
 "$(MODULE_OBJECT)"; \
	 if [ $$? -eq 0 ]; then \
	 exit 0; \
	 fi; \
	fi; \
	"$(MOD_SIGN_CMD)" "$(MODSECKEY)" "$(MODPUBKEY)" $(MODULE_OBJECT)

#
# Build the NVIDIA kernel module with KBUILD. Verify that the user posesses
# sufficient privileges. Rebuild the module dependency file.
#

module-install: suser-sanity-check module
	$(NVQ)mkdir -p $(MODULE_ROOT)/video; \
	install -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \
	PATH="$(PATH):/bin:/sbin" depmod -a

#
# This target builds, then installs, then creates device nodes and inserts
# the module, if successful.
#

package-install: module-install rmmod-sanity-check
	$(NVQ)PATH="$(PATH):/bin:/sbin" modprobe $(MODULE_NAME) && \
	echo "$(MODULE_OBJECT) installed successfully.";

#
# Check if the linker script module-common.lds exists. If it does, pass that
# as a linker option (via variable MODULE_COMMON_SCRIPT) while building the 
# kernel interface file. This script does some processing on the module symbols
# on which the Linux kernel's module resolution is dependent and hence must be 
# used whenever present.
#

LD_SCRIPT ?= $(KERNEL_SOURCES)/scripts/module-common.lds
MODULE_COMMON_SCRIPT := $(if $(wildcard $(LD_SCRIPT)),-T $(LD_SCRIPT))

#
# Build an object file suitable for further processing by the installer
# and inclusion as a precompiled kernel interface file. Note the
# dependency on 'module', and not just the input object files. This is
# because we rely on KBUILD to produce the latter as part of the
# full kernel module build. In the multiple NVIDIA kernel module case, 
# only the required target corresponding to the specified precompiled 
# kernel interface is built.
#

$(KERNEL_GLUE_NAME): $(MODULE_OBJECT)
	$(NVQ)$(LD) $(EXTRA_LDFLAGS) $(MODULE_COMMON_SCRIPT) -r -o $(KERNEL_GLUE_NAME) $(KERNEL_GLUE_OBJS)

#
# Support hack, KBUILD isn't prepared to clean up after external modules.
#

clean:
	$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)
	$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags
	$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*
	$(NVQ)$(RM) -f $(MODULE_NAME)*.mod* $(VERSION_HEADER) *~
	$(NVQ)$(RM) -f conftest*.c conftest.h
	$(NVQ)$(RM) -rf conftest
	$(NVQ)$(RM) -rf Module*.symvers .tmp_versions modules.order
	$(NVQ)$(RM) -f $(CORE_OBJS) .*.d

#
# This target just prints the kernel module filename (for use by the
# installer).
#

print-module-filename:
	@echo $(MODULE_OBJECT)

# End of Makefile section
endif

````
### File: `dkms.conf`

````conf
PACKAGE_NAME="nvidia"
PACKAGE_VERSION="340.108"
BUILT_MODULE_NAME[0]="$PACKAGE_NAME"
DEST_MODULE_LOCATION[0]="/kernel/drivers/video"
MAKE[0]="make module KERNEL_UNAME=${kernelver}"
CLEAN="make clean"
AUTOINSTALL="yes"

````
### File: `os-interface.c`

````c
/* _NVRM_COPYRIGHT_BEGIN_
 *
 * Copyright 1999-2013 by NVIDIA Corporation.  All rights reserved.  All
 * information contained herein is proprietary and confidential to NVIDIA
 * Corporation.  Any use, reproduction, or disclosure without the written
 * permission of NVIDIA Corporation is prohibited.
 *
 * _NVRM_COPYRIGHT_END_
 */

#define  __NO_VERSION__
#include "nv-misc.h"

#include "os-interface.h"
#include "nv-linux.h"
#include "nv-time.h"

RM_STATUS NV_API_CALL os_disable_console_access(void)
{
    NV_ACQUIRE_CONSOLE_SEM();
    return RM_OK;
}

RM_STATUS NV_API_CALL os_enable_console_access(void)
{
    NV_RELEASE_CONSOLE_SEM();
    return RM_OK;
}

typedef struct semaphore os_mutex_t;

//
// os_alloc_mutex - Allocate the RM mutex
//
//  ppMutex - filled in with pointer to opaque structure to mutex data type
//
RM_STATUS NV_API_CALL os_alloc_mutex
(
    void **ppMutex
)
{
    RM_STATUS rmStatus;
    os_mutex_t *os_mutex;

    rmStatus = os_alloc_mem(ppMutex, sizeof(os_mutex_t));
    if (rmStatus != RM_OK)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate mutex!\n");
        return rmStatus;
    }
    os_mutex = (os_mutex_t *)*ppMutex;
    NV_INIT_MUTEX(os_mutex);

    return RM_OK;
}

//
// os_free_mutex - Free resources associated with mutex allocated
//                via os_alloc_mutex above. 
//
//  pMutex - Pointer to opaque structure to mutex data type
//
void NV_API_CALL os_free_mutex
(
    void  *pMutex
)
{
    os_mutex_t *os_mutex = (os_mutex_t *)pMutex;

    if (os_mutex != NULL)
    {
        os_free_mem(pMutex);
    }
}

//
//  pMutex - Pointer to opaque structure to mutex data type
//

RM_STATUS NV_API_CALL os_acquire_mutex
(
    void  *pMutex
)
{
    os_mutex_t *os_mutex = (os_mutex_t *)pMutex;

    if (!NV_MAY_SLEEP())
    {
        return RM_ERR_INVALID_REQUEST;
    }
    down(os_mutex);

    return RM_OK;
}

RM_STATUS NV_API_CALL os_cond_acquire_mutex
(
    void * pMutex
)
{
    os_mutex_t *os_mutex = (os_mutex_t *)pMutex;
    if (!NV_MAY_SLEEP())
    {
        return RM_ERR_INVALID_REQUEST;
    }

    if (down_trylock(os_mutex))
    {
        return RM_ERR_TIMEOUT_RETRY;
    }

    return RM_OK;
}


void NV_API_CALL os_release_mutex
(
    void *pMutex
)
{
    os_mutex_t *os_mutex = (os_mutex_t *)pMutex;
    up(os_mutex);
}

typedef struct os_semaphore_s
{
    struct completion  completion;
    nv_spinlock_t      lock;
    NvS32              count;
    NvS32              limit;
} os_semaphore_t;


void* NV_API_CALL os_alloc_semaphore
(
    NvU32 initialValue,
    NvU32 limit
)
{
    RM_STATUS rmStatus;
    os_semaphore_t *os_sema;

    rmStatus = os_alloc_mem((void *)&os_sema, sizeof(os_semaphore_t));
    if (rmStatus != RM_OK)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate semaphore!\n");
        return NULL;
    }

    init_completion(&os_sema->completion);
    NV_SPIN_LOCK_INIT(&os_sema->lock);
    os_sema->count = initialValue;
    os_sema->limit = limit;

    return (void *)os_sema;
}

void NV_API_CALL os_free_semaphore
(
    void *pSema
)
{
    os_semaphore_t *os_sema = (os_semaphore_t *)pSema;

    os_free_mem(os_sema);
}

RM_STATUS NV_API_CALL os_acquire_semaphore
(
    void *pSema
)
{
    os_semaphore_t *os_sema = (os_semaphore_t *)pSema;
    unsigned long old_irq;

    NV_SPIN_LOCK_IRQSAVE(&os_sema->lock, old_irq);
    if (os_sema->count <= 0)
    {
        os_sema->count--;
        NV_SPIN_UNLOCK_IRQRESTORE(&os_sema->lock, old_irq);
        wait_for_completion(&os_sema->completion);
    }
    else
    {
        os_sema->count--;
        NV_SPIN_UNLOCK_IRQRESTORE(&os_sema->lock, old_irq);
    }

    return RM_OK;
}

RM_STATUS NV_API_CALL os_release_semaphore
(
    void *pSema
)
{
    os_semaphore_t *os_sema = (os_semaphore_t *)pSema;
    unsigned long old_irq;
    BOOL doWakeup = FALSE;

    NV_SPIN_LOCK_IRQSAVE(&os_sema->lock, old_irq);
    if (os_sema->count < 0)
    {
        doWakeup = TRUE;
    }
    os_sema->count++;
    NV_SPIN_UNLOCK_IRQRESTORE(&os_sema->lock, old_irq);

    if (doWakeup)
        complete(&os_sema->completion);

    return RM_OK;
}

BOOL NV_API_CALL os_semaphore_may_sleep(void)
{
    return NV_MAY_SLEEP();
}

BOOL NV_API_CALL os_is_isr(void)
{
    return (nv_in_hardirq());
}

// return TRUE if the caller is the super-user
BOOL NV_API_CALL os_is_administrator(
    PHWINFO pDev
)
{
    return NV_IS_SUSER();
}

NvU32 NV_API_CALL os_get_page_size(void)
{
    return PAGE_SIZE;
}

NvU64 NV_API_CALL os_get_page_mask(void)
{
    return NV_PAGE_MASK;
}

NvU8 NV_API_CALL os_get_page_shift(void)
{
    return PAGE_SHIFT;
}

NvU64 NV_API_CALL os_get_num_phys_pages(void)
{
    return (NvU64)NV_NUM_PHYSPAGES;
}

char* NV_API_CALL os_string_copy(
    char *dst,
    const char *src
)
{
    return strcpy(dst, src);
}

NvU32 NV_API_CALL os_string_length(
    const char* str
)
{
    return strlen(str);
}

NvU8* NV_API_CALL os_mem_copy(
    NvU8       *dst,
    const NvU8 *src,
    NvU32       length
)
{
    NvU8 *ret = dst;
    NvU32 dwords, bytes = length;

    if ((length >= 128) &&
        (((NvUPtr)dst & 3) == 0) & (((NvUPtr)src & 3) == 0))
    {
        dwords = (length / sizeof(NvU32));
        bytes = (length % sizeof(NvU32));

        while (dwords != 0)
        {
            *(NvU32 *)dst = *(const NvU32 *)src;
            dst += sizeof(NvU32);
            src += sizeof(NvU32);
            dwords--;
        }
    }

    while (bytes != 0)
    {
        *dst = *src;
        dst++;
        src++;
        bytes--;
    }

    return ret;
}

RM_STATUS NV_API_CALL os_memcpy_from_user(
    void       *to,
    const void *from,
    NvU32       n
)
{
    return (NV_COPY_FROM_USER(to, from, n) ? RM_ERR_INVALID_ADDRESS : RM_OK);
}

RM_STATUS NV_API_CALL os_memcpy_to_user(
    void       *to,
    const void *from,
    NvU32       n
)
{
    return (NV_COPY_TO_USER(to, from, n) ? RM_ERR_INVALID_ADDRESS : RM_OK);
}

void* NV_API_CALL os_mem_set(
    void  *dst,
    NvU8   c,
    NvU32  length
)
{
    NvU8 *ret = dst;
    NvU32 bytes = length;

    while (bytes != 0)
    {
        *(NvU8 *)dst = c;
        dst = ((NvU8 *)dst + 1);
        bytes--;
    }

    return ret;
}

NvS32 NV_API_CALL os_mem_cmp(
    const NvU8 *buf0,
    const NvU8* buf1,
    NvU32 length
)
{
    return memcmp(buf0, buf1, length);
}


/*
 * Operating System Memory Functions
 *
 * There are 2 interesting aspects of resource manager memory allocations
 * that need special consideration on Linux:
 *
 * 1. They are typically very large, (e.g. single allocations of 164KB)
 *
 * 2. The resource manager assumes that it can safely allocate memory in
 *    interrupt handlers.
 *
 * The first requires that we call vmalloc, the second kmalloc. We decide
 * which one to use at run time, based on the size of the request and the
 * context. Allocations larger than 128KB require vmalloc, in the context
 * of an ISR they fail.
 */

#define KMALLOC_LIMIT 131072
#define VMALLOC_ALLOCATION_SIZE_FLAG (1 << 0)

RM_STATUS NV_API_CALL os_alloc_mem(
    void **address,
    NvU64 size
)
{
    unsigned long alloc_size;

    if (address == NULL)
        return RM_ERR_INVALID_ARGUMENT;

    *address = NULL;
    NV_MEM_TRACKING_PAD_SIZE(size);

    //
    // NV_KMALLOC, nv_vmalloc take an input of 4 bytes in x86. To avoid 
    // truncation and wrong allocation, below check is required.
    //
    alloc_size = size;

    if (alloc_size != size)
        return RM_ERR_INVALID_LIMIT;

    if (!NV_MAY_SLEEP())
    {
        if (alloc_size <= KMALLOC_LIMIT)
            NV_KMALLOC_ATOMIC(*address, alloc_size);
    }
    else
    {
        if (alloc_size <= KMALLOC_LIMIT)
        {
            NV_KMALLOC(*address, alloc_size);
        }
        if (*address == NULL)
        {
            NV_VMALLOC(*address, alloc_size);
            alloc_size |= VMALLOC_ALLOCATION_SIZE_FLAG;
        }
    }

    NV_MEM_TRACKING_HIDE_SIZE(address, alloc_size);

    return ((*address != NULL) ? RM_OK : RM_ERR_NO_MEMORY);
}

void NV_API_CALL os_free_mem(void *address)
{
    NvU32 size;

    NV_MEM_TRACKING_RETRIEVE_SIZE(address, size);

    if (size & VMALLOC_ALLOCATION_SIZE_FLAG)
    {
        size &= ~VMALLOC_ALLOCATION_SIZE_FLAG;
        NV_VFREE(address, size);
    }
    else
        NV_KFREE(address, size);
}


/*****************************************************************************
*
*   Name: osGetCurrentTime
*
*****************************************************************************/

RM_STATUS NV_API_CALL os_get_current_time(
    NvU32 *seconds,
    NvU32 *useconds
)
{
    nv_timeval tm;

    nv_gettimeofday(&tm);

    *seconds = tm.tv_sec;
    *useconds = tm.tv_usec;

    return RM_OK;
}

//---------------------------------------------------------------------------
//
//  Misc services.
//
//---------------------------------------------------------------------------

#define NV_MSECS_PER_JIFFIE         (1000 / HZ)
#define NV_MSECS_TO_JIFFIES(msec)   ((msec) * HZ / 1000)
#define NV_USECS_PER_JIFFIE         (1000000 / HZ)
#define NV_USECS_TO_JIFFIES(usec)   ((usec) * HZ / 1000000)

// #define NV_CHECK_DELAY_ACCURACY 1

/*
 * It is generally a bad idea to use udelay() to wait for more than
 * a few milliseconds. Since the caller is most likely not aware of
 * this, we use mdelay() for any full millisecond to be safe.
 */

RM_STATUS NV_API_CALL os_delay_us(NvU32 MicroSeconds)
{
    unsigned long mdelay_safe_msec;
    unsigned long usec;

#ifdef NV_CHECK_DELAY_ACCURACY
    nv_timeval tm1, tm2;

    nv_gettimeofday(&tm1);
#endif

    if (nv_in_hardirq() && (MicroSeconds > NV_MAX_ISR_DELAY_US))
        return RM_ERROR;
    
    mdelay_safe_msec = MicroSeconds / 1000;
    if (mdelay_safe_msec)
        mdelay(mdelay_safe_msec);

    usec = MicroSeconds % 1000;
    if (usec)
        udelay(usec);

#ifdef NV_CHECK_DELAY_ACCURACY
    nv_gettimeofday(&tm2);
    nv_printf(NV_DBG_ERRORS, "NVRM: osDelayUs %d: 0x%x 0x%x\n",
        MicroSeconds, tm2.tv_sec - tm1.tv_sec, tm2.tv_usec - tm1.tv_usec);
#endif

    return RM_OK;
}

/* 
 * On Linux, a jiffie represents the time passed in between two timer
 * interrupts. The number of jiffies per second (HZ) varies across the
 * supported platforms. On i386, where HZ is 100, a timer interrupt is
 * generated every 10ms; the resolution is a lot better on ia64, where
 * HZ is 1024. NV_MSECS_TO_JIFFIES should be accurate independent of
 * the actual value of HZ; any partial jiffies will be 'floor'ed, the
 * remainder will be accounted for with mdelay().
 */

RM_STATUS NV_API_CALL os_delay(NvU32 MilliSeconds)
{
    unsigned long MicroSeconds;
    unsigned long jiffies;
    unsigned long mdelay_safe_msec;
    nv_timeval tm_end, tm_aux;
#ifdef NV_CHECK_DELAY_ACCURACY
    nv_timeval tm_start;
#endif

    nv_gettimeofday(&tm_aux);
#ifdef NV_CHECK_DELAY_ACCURACY
    tm_start = tm_aux;
#endif

    if (nv_in_hardirq() && (MilliSeconds > NV_MAX_ISR_DELAY_MS))
        return RM_ERROR;

    if (!NV_MAY_SLEEP()) 
    {
        mdelay(MilliSeconds);
        return RM_OK;
    }

    MicroSeconds = MilliSeconds * 1000;
    tm_end.tv_usec = MicroSeconds;
    tm_end.tv_sec = 0;
    NV_TIMERADD(&tm_aux, &tm_end, &tm_end);

    /* do we have a full jiffie to wait? */
    jiffies = NV_USECS_TO_JIFFIES(MicroSeconds);

    if (jiffies)
    {
        //
        // If we have at least one full jiffy to wait, give up
        // up the CPU; since we may be rescheduled before
        // the requested timeout has expired, loop until less
        // than a jiffie of the desired delay remains.
        //
        set_current_state(TASK_INTERRUPTIBLE);
        do
        {
            schedule_timeout(jiffies);
            nv_gettimeofday(&tm_aux);
            if (NV_TIMERCMP(&tm_aux, &tm_end, <))
            {
                NV_TIMERSUB(&tm_end, &tm_aux, &tm_aux);
                MicroSeconds = tm_aux.tv_usec + tm_aux.tv_sec * 1000000;
            }
            else
                MicroSeconds = 0;
        } while ((jiffies = NV_USECS_TO_JIFFIES(MicroSeconds)) != 0);
    }

    if (MicroSeconds > 1000)
    {
        mdelay_safe_msec = MicroSeconds / 1000;
        mdelay(mdelay_safe_msec);
        MicroSeconds %= 1000;
    }
    if (MicroSeconds)
    {
        udelay(MicroSeconds);
    }
#ifdef NV_CHECK_DELAY_ACCURACY
    nv_gettimeofday(&tm_aux);
    timersub(&tm_aux, &tm_start, &tm_aux);
    nv_printf(NV_DBG_ERRORS, "NVRM: osDelay %dmsec: %d.%06dsec\n",
        MilliSeconds, tm_aux.tv_sec, tm_aux.tv_usec);
#endif

    return RM_OK;
}

NvU64 NV_API_CALL os_get_cpu_frequency(void)
{
    NvU64 cpu_hz = 0;
#if defined(CONFIG_CPU_FREQ) && !defined(NV_VMWARE)
    cpu_hz = (cpufreq_get(0) * 1000);
#elif (defined(NVCPU_X86) || defined(NVCPU_X86_64))
    NvU64 tsc[2];

    tsc[0] = nv_rdtsc();
    mdelay(250);
    tsc[1] = nv_rdtsc();

    cpu_hz = ((tsc[1] - tsc[0]) * 4);
#endif
    return cpu_hz;
}

NvU32 NV_API_CALL os_get_current_process(void)
{
    return NV_GET_CURRENT_PROCESS();
}

RM_STATUS NV_API_CALL os_get_current_thread(NvU64 *threadId)
{
    if (in_interrupt())
        *threadId = 0;
    else
        *threadId = (NvU64) current->pid;

    return RM_OK;
}

/*******************************************************************************/
/*                                                                             */
/* Debug and logging utilities follow                                          */
/*                                                                             */
/*******************************************************************************/


// The current debug display level (default to maximum debug level)
NvU32 cur_debuglevel = 0xffffffff;


//
// this is what actually outputs the data.
//
inline void NV_API_CALL out_string(const char *str)
{
#if defined(DEBUG)
    static int was_newline = 0;

    if (NV_NUM_CPUS() > 1 && was_newline)
    {
        printk("%d: %s", get_cpu(), str);
        put_cpu();
    }
    else
#endif
        printk("%s", str);

#if defined(DEBUG)
    if (NV_NUM_CPUS() > 1)
    {
        int len, i;

        len = strlen(str);
        if (len > 5) i = 5;
        else         i = len;
        was_newline = 0;
        while (i >= 0)
        {
            if (str[len - i] == '\n') was_newline = 1;
            i--;
        }
    }
#endif
}    



#define MAX_ERROR_STRING 512

/*
 * nv_printf() prints to the "error" log for the driver.
 * Just like printf, adds no newlines or names
 * Returns the number of characters written.
 */

static char nv_error_string[MAX_ERROR_STRING];

int NV_API_CALL nv_printf(
    NvU32 debuglevel,
    const char *printf_format,
    ...
  )
{
    char *p = nv_error_string;
    va_list arglist;
    int chars_written = 0;

    if (debuglevel >= ((cur_debuglevel>>4)&0x3))
    {
        va_start(arglist, printf_format);
        chars_written = vsnprintf(p, sizeof(nv_error_string), printf_format, arglist);
        va_end(arglist);
        out_string(p);
    }

    return chars_written;
}

void NV_API_CALL nv_prints(
    NvU32 debuglevel,
    const char *string
)
{
    char *s = NULL, *p = (char *)string;
    int l = 0, n = 0;

    if (debuglevel >= ((cur_debuglevel>>4)&0x3))
    {
        while ((s = strchr(p, '\n')) != NULL)
        {
            sprintf(nv_error_string, "NVRM: ");
            l = strlen(nv_error_string);
            n = NV_MIN((s - p) + 2, (MAX_ERROR_STRING - l));
            snprintf(nv_error_string + l, n, "%s", p);
            nv_error_string[MAX_ERROR_STRING - 1] = '\0';
            printk("%s", nv_error_string);
            p = s + 1;
        }
    }
}

NvS32 NV_API_CALL os_snprintf(
    char *buf,
    NvU32 size,
    const char *fmt,
    ...
)
{
    va_list arglist;
    int chars_written;

    va_start(arglist, fmt);
    chars_written = vsnprintf(buf, size, fmt, arglist);
    va_end(arglist);

    return chars_written;
}

void NV_API_CALL os_log_error(
    NvU32 log_level,
    NvU32 error_number,
    const char *fmt,
    va_list ap
)
{
    char    *sys_log_level;
    int     l;

    switch (log_level) {
    case NV_DBG_INFO:
        sys_log_level = KERN_INFO;
        break;
    case NV_DBG_SETUP:
        sys_log_level = KERN_DEBUG;
        break;
    case NV_DBG_USERERRORS:
        sys_log_level = KERN_NOTICE;
        break;
    case NV_DBG_WARNINGS:
        sys_log_level = KERN_WARNING;
        break;
    case NV_DBG_ERRORS:
    default:
        sys_log_level = KERN_ERR;
        break;
    }

    strcpy(nv_error_string, sys_log_level);
    strcat(nv_error_string, "NVRM: ");
    l = strlen(nv_error_string);
    vsnprintf(nv_error_string + l, MAX_ERROR_STRING - l, fmt, ap);
    nv_error_string[MAX_ERROR_STRING - 1] = 0;

    printk("%s", nv_error_string);
}

void NV_API_CALL os_io_write_byte(
    NvU32 address,
    NvU8 value
)
{
    outb(value, address);
}

void NV_API_CALL os_io_write_word(
    NvU32 address,
    NvU16 value
)
{
    outw(value, address);
}

void NV_API_CALL os_io_write_dword(
    NvU32 address,
    NvU32 value
)
{
    outl(value, address);
}

NvU8 NV_API_CALL os_io_read_byte(
    NvU32 address
)
{
    return inb(address);
}

NvU16 NV_API_CALL os_io_read_word(
    NvU32 address
)
{
    return inw(address);
}

NvU32 NV_API_CALL os_io_read_dword(
    NvU32 address
)
{
    return inl(address);
}


static NvBool NV_API_CALL xen_support_fully_virtualized_kernel(void)
{
#if defined(NV_XEN_SUPPORT_FULLY_VIRTUALIZED_KERNEL)
    return (os_is_vgx_hyper());
#endif
    return FALSE;
}

void* NV_API_CALL os_map_kernel_space(
    NvU64 start,
    NvU64 size_bytes,
    NvU32 mode,
    NvU32 memType
)
{
    void *vaddr;

    if (!xen_support_fully_virtualized_kernel() && start == 0)
    {
        if (mode != NV_MEMORY_CACHED)
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: os_map_kernel_space: won't map address 0x%0llx UC!\n", start);
            return NULL;
        }
        else
            return (void *)PAGE_OFFSET;
    }

    if (!NV_MAY_SLEEP())
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: os_map_kernel_space: can't map 0x%0llx, invalid context!\n", start);
        os_dbg_breakpoint();
        return NULL;
    }

#if defined(NVCPU_X86)
    if (start > 0xffffffff)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: os_map_kernel_space: can't map > 32-bit address 0x%0llx!\n", start);
        os_dbg_breakpoint();
        return NULL;
    }
#endif

    switch (mode)
    {
        case NV_MEMORY_CACHED:
            NV_IOREMAP_CACHE(vaddr, start, size_bytes);
            break;
        case NV_MEMORY_WRITECOMBINED:
            NV_IOREMAP_WC(vaddr, start, size_bytes);
            break;
        case NV_MEMORY_UNCACHED:
        case NV_MEMORY_DEFAULT:
            NV_IOREMAP_NOCACHE(vaddr, start, size_bytes);
            break;
        default:
            nv_printf(NV_DBG_ERRORS,
                "NVRM: os_map_kernel_space: unsupported mode!\n");
            return NULL;
    }

    return vaddr;
}

void NV_API_CALL os_unmap_kernel_space(
    void *addr,
    NvU64 size_bytes
)
{
    if (addr == (void *)PAGE_OFFSET)
        return;

    NV_IOUNMAP(addr, size_bytes);
}

// flush the cpu's cache, uni-processor version
RM_STATUS NV_API_CALL os_flush_cpu_cache()
{
    CACHE_FLUSH();
    return RM_OK;
}

// flush the cache of all cpus
RM_STATUS NV_API_CALL os_flush_cpu_cache_all()
{
#if defined(NVCPU_FAMILY_ARM)
    CACHE_FLUSH_ALL();
#if defined(NVCPU_ARM) && defined(NV_OUTER_FLUSH_ALL_PRESENT)
    /* flush the external L2 cache in cortex-A9 and cortex-a15 */
    OUTER_FLUSH_ALL();
#endif
    return RM_OK;
#endif
    return RM_ERR_NOT_SUPPORTED;
}

// Flush and/or invalidate a range of memory in user space.
// start, end are the user virtual addresses
// physStart, physEnd are the corresponding physical addresses
// Start addresses are inclusive, end addresses exclusive
// The flags argument states whether to flush, invalidate, or do both
RM_STATUS NV_API_CALL os_flush_user_cache(NvU64 start, NvU64 end, 
                                          NvU64 physStart, NvU64 physEnd, 
                                          NvU32 flags)
{
#if defined(NVCPU_FAMILY_ARM)
    if (!NV_MAY_SLEEP())
    {
        return RM_ERR_NOT_SUPPORTED;
    }

    if (flags & OS_UNIX_FLUSH_USER_CACHE)
    {
#if defined(NVCPU_AARCH64)
        //
        // The Linux kernel does not export an interface for flushing a range,
        // although it is possible. For now, just flush the entire cache to be
        // safe.
        //
        CACHE_FLUSH_ALL();
#else
        // Flush L1 cache
        __cpuc_flush_dcache_area((void *)(NvU32)start, (NvU32)(end-start));
#if defined(OUTER_FLUSH_RANGE)
        // Now flush L2 cache.
        OUTER_FLUSH_RANGE((NvU32)physStart, (NvU32)physEnd);
#endif
#endif
    }

    if (flags & OS_UNIX_INVALIDATE_USER_CACHE)
    {
        // Invalidate L1/L2 cache
        dma_sync_single_for_device(NULL, (dma_addr_t) physStart, (NvU32)(physEnd - physStart), DMA_FROM_DEVICE);
    }
    return RM_OK;
#else
    return RM_ERR_NOT_SUPPORTED;
#endif
}

void NV_API_CALL os_flush_cpu_write_combine_buffer()
{
    WRITE_COMBINE_FLUSH();
}

// override initial debug level from registry
void NV_API_CALL os_dbg_init(void)
{
    NvU32 new_debuglevel;
    nv_stack_t *sp = NULL;

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return;
    }

    if (RM_OK == rm_read_registry_dword(sp, NULL,
                                        "NVreg",
                                        "ResmanDebugLevel",
                                        &new_debuglevel))
    {
        if (new_debuglevel != (NvU32)~0)
            cur_debuglevel = new_debuglevel;
    }

    NV_KMEM_CACHE_FREE_STACK(sp);
}

void NV_API_CALL os_dbg_set_level(NvU32 new_debuglevel)
{
    nv_printf(NV_DBG_SETUP, "NVRM: Changing debuglevel from 0x%x to 0x%x\n",
        cur_debuglevel, new_debuglevel);
    cur_debuglevel = new_debuglevel;
}

RM_STATUS NV_API_CALL os_schedule(void)
{
    if (NV_MAY_SLEEP())
    {
        set_current_state(TASK_INTERRUPTIBLE);
        schedule_timeout(1);
        return RM_OK;
    }
    else
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: os_schedule: Attempted to yield"
                                 " the CPU while in atomic or interrupt"
                                 " context\n");
        return RM_ERR_ILLEGAL_ACTION;
    }
}

static void os_execute_work_item(
    NV_TASKQUEUE_DATA_T *data
)
{
    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);
    nv_stack_t *sp = NULL;

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return;
    }

    rm_execute_work_item(sp, work->data);

    os_free_mem((void *)work);

    NV_KMEM_CACHE_FREE_STACK(sp);
}

RM_STATUS NV_API_CALL os_queue_work_item(
    void *nv_work
)
{
    RM_STATUS status;
    nv_work_t *work;

    status = os_alloc_mem((void **)&work, sizeof(nv_work_t));

    if (RM_OK != status)
        return status;

    work->data = nv_work;

    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,
                      (void *)work);
    NV_TASKQUEUE_SCHEDULE(&work->task);

    return RM_OK;
}

RM_STATUS NV_API_CALL os_flush_work_queue(void)
{
    if (NV_MAY_SLEEP())
    {
        NV_TASKQUEUE_FLUSH();
        return RM_OK;
    }
    else
    {
        nv_printf(NV_DBG_ERRORS,
                  "NVRM: os_flush_work_queue: attempted to execute passive"
                  "work from an atomic or interrupt context.\n");
        return RM_ERR_ILLEGAL_ACTION;
    }
}

void NV_API_CALL os_dbg_breakpoint(void)
{
#if defined(DEBUG)
  #if defined(CONFIG_X86_REMOTE_DEBUG) || defined(CONFIG_KGDB) || defined(CONFIG_XMON)
    #if defined(NVCPU_X86) || defined(NVCPU_X86_64)
        __asm__ __volatile__ ("int $3");
    #elif defined(NVCPU_ARM)
        __asm__ __volatile__ (".word %c0" :: "i" (KGDB_COMPILED_BREAK));
    #elif defined(NVCPU_AARCH64)
        # warning "Need to implement os_dbg_breakpoint() for aarch64"
    #elif defined(NVCPU_PPC64LE)
        __asm__ __volatile__ ("trap");
    #endif // NVCPU_X86 || NVCPU_X86_64
  #elif defined(CONFIG_KDB)
      KDB_ENTER();
  #endif // CONFIG_X86_REMOTE_DEBUG || CONFIG_KGDB || CONFIG_XMON
#endif // DEBUG
}

NvU32 NV_API_CALL os_get_cpu_number()
{
    NvU32 cpu_id = get_cpu();
    put_cpu();
    return cpu_id;
}

NvU32 NV_API_CALL os_get_cpu_count()
{
    return NV_NUM_CPUS();
}

void NV_API_CALL os_register_compatible_ioctl(NvU32 cmd, NvU32 size)
{
#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \
  !defined(NV_FILE_OPERATIONS_HAS_COMPAT_IOCTL)
    unsigned int request = _IOWR(NV_IOCTL_MAGIC, cmd, char[size]);
    register_ioctl32_conversion(request, (void *)sys_ioctl);
#endif
}

void NV_API_CALL os_unregister_compatible_ioctl(NvU32 cmd, NvU32 size)
{
#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \
  !defined(NV_FILE_OPERATIONS_HAS_COMPAT_IOCTL)
    unsigned int request = _IOWR(NV_IOCTL_MAGIC, cmd, char[size]);
    unregister_ioctl32_conversion(request);
#endif
}

BOOL NV_API_CALL os_pat_supported(void)
{
#if !defined(NV_VMWARE)
    return (nv_pat_mode != NV_PAT_MODE_DISABLED);
#else
    return TRUE;
#endif
}

BOOL NV_API_CALL os_is_efi_enabled(void)
{
    return NV_EFI_ENABLED();
}

RM_STATUS NV_API_CALL os_get_efi_screen_info(
    NvU64 *pPhysicalAddress,
    NvU32 *pHeight,
    NvU32 *pPitch
)
{
#if !defined(NV_VMWARE) && (defined(NVCPU_X86) || defined(NVCPU_X86_64))
    if (NV_EFI_ENABLED())
    {
#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 20, 0)
        const struct screen_info *si = &sysfb_primary_display.screen;
#else
        const struct screen_info *si = &screen_info;
#endif
        *pPhysicalAddress = si->lfb_base;
#if defined(VIDEO_CAPABILITY_64BIT_BASE)
        *pPhysicalAddress |= (NvU64)si->ext_lfb_base << 32;
#endif
        *pHeight = si->lfb_height;
        *pPitch = si->lfb_linelength;
        return RM_OK;
    }
#endif
    return RM_ERR_NOT_SUPPORTED;
}

void NV_API_CALL os_dump_stack()
{
#if defined(DEBUG)
    dump_stack();
#endif
}

typedef struct os_spinlock_s
{
    nv_spinlock_t      lock;
    unsigned long      eflags;
} os_spinlock_t;

RM_STATUS NV_API_CALL os_alloc_spinlock(void **ppSpinlock)
{
    RM_STATUS rmStatus;
    os_spinlock_t *os_spinlock;

    rmStatus = os_alloc_mem(ppSpinlock, sizeof(os_spinlock_t));
    if (rmStatus != RM_OK)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate spinlock!\n");
        return rmStatus;
    }

    os_spinlock = (os_spinlock_t *)*ppSpinlock;
    NV_SPIN_LOCK_INIT(&os_spinlock->lock);
    os_spinlock->eflags = 0;
    return RM_OK;
}

void NV_API_CALL os_free_spinlock(void *pSpinlock)
{
    os_free_mem(pSpinlock);
}

NvU64 NV_API_CALL os_acquire_spinlock(void *pSpinlock)
{
    os_spinlock_t *os_spinlock = (os_spinlock_t *)pSpinlock;
    unsigned long eflags;

    NV_SPIN_LOCK_IRQSAVE(&os_spinlock->lock, eflags);
    os_spinlock->eflags = eflags;

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
    eflags &= X86_EFLAGS_IF;
#elif defined(NVCPU_FAMILY_ARM)
    eflags &= PSR_I_BIT;
#endif
    return eflags;
}

void NV_API_CALL os_release_spinlock(void *pSpinlock, NvU64 oldIrql)
{
    os_spinlock_t *os_spinlock = (os_spinlock_t *)pSpinlock;
    unsigned long eflags;

    eflags = os_spinlock->eflags;
    os_spinlock->eflags = 0;
    NV_SPIN_UNLOCK_IRQRESTORE(&os_spinlock->lock, eflags);
}

RM_STATUS NV_API_CALL os_get_address_space_info(
    NvU64 *userStartAddress,
    NvU64 *userEndAddress,
    NvU64 *kernelStartAddress,
    NvU64 *kernelEndAddress
)
{
    RM_STATUS status = RM_OK;

#if !defined(CONFIG_X86_4G) && !defined(NV_VMWARE)
    *kernelStartAddress = PAGE_OFFSET;
    *kernelEndAddress = (NvUPtr)0xffffffffffffffffULL;
    *userStartAddress = 0;
    *userEndAddress = TASK_SIZE;
#else
    *kernelStartAddress = 0;
    *kernelEndAddress = 0;   /* invalid */
    *userStartAddress = 0;
    *userEndAddress = 0;     /* invalid */
    status = RM_ERR_NOT_SUPPORTED;
#endif
    return status;
}

#define NV_KERNEL_RELEASE    ((LINUX_VERSION_CODE >> 16) & 0x0ff)
#define NV_KERNEL_VERSION    ((LINUX_VERSION_CODE >> 8)  & 0x0ff)
#define NV_KERNEL_SUBVERSION ((LINUX_VERSION_CODE)       & 0x0ff)

RM_STATUS NV_API_CALL os_get_version_info(os_version_info * pOsVersionInfo)
{
    RM_STATUS status      = RM_OK;

    pOsVersionInfo->os_major_version = NV_KERNEL_RELEASE;
    pOsVersionInfo->os_minor_version = NV_KERNEL_VERSION;
    pOsVersionInfo->os_build_number  = NV_KERNEL_SUBVERSION;

#if defined(UTS_RELEASE)
    do
    {
        char * version_string = NULL;
        status = os_alloc_mem((void **)&version_string,
                              (strlen(UTS_RELEASE) + 1));
        if (status != RM_OK)
        {
            return status;
        }
        strcpy(version_string, UTS_RELEASE);
        pOsVersionInfo->os_build_version_str = version_string;
    }while(0);
#endif

#if defined(UTS_VERSION)
    do
    {
        char * date_string    = NULL;
        status = os_alloc_mem((void **)&date_string, (strlen(UTS_VERSION) + 1));
        if (status != RM_OK)
        {
            return status;
        }
        strcpy(date_string, UTS_VERSION);
        pOsVersionInfo->os_build_date_plus_str = date_string;
    }while(0);
#endif

    return status;
}

NvBool NV_API_CALL os_is_xen_dom0(void)
{
#if defined(NV_DOM0_KERNEL_PRESENT)
    return TRUE;
#else
    return FALSE;
#endif
}

NvBool NV_API_CALL os_is_vgx_hyper(void)
{
#if defined(NV_VGX_HYPER)
    return TRUE;
#else
    return FALSE;
#endif
}

void NV_API_CALL os_bug_check(NvU32 bugCode, const char *bugCodeStr)
{
    panic(bugCodeStr);
}


````
### File: `nv-workqueue.c`

*File does not exist.*
### File: `nv-gvi.c`

````c

/* _NVRM_COPYRIGHT_BEGIN_
 *
 * Copyright 2009 by NVIDIA Corporation.  All rights reserved.  All
 * information contained herein is proprietary and confidential to NVIDIA
 * Corporation.  Any use, reproduction, or disclosure without the written
 * permission of NVIDIA Corporation is prohibited.
 *
 * _NVRM_COPYRIGHT_END_
 */


#include "nv-misc.h"
#include "os-interface.h"
#include "nv-linux.h"
#include "nv-reg.h"
#include "rmil.h"

irqreturn_t nv_gvi_kern_isr(
    int   irq,
    void *arg
#if !defined(NV_IRQ_HANDLER_T_PRESENT) || (NV_IRQ_HANDLER_T_ARGUMENT_COUNT == 3)
    ,struct pt_regs *regs
#endif
)
{
    nv_linux_state_t *nvl = (void *) arg;
    nv_state_t *nv = NV_STATE_PTR(nvl);
    NvU32 need_to_run_bottom_half = 0;
    BOOL ret = TRUE;

    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);
    if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))
    {
        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);
    }

    return IRQ_RETVAL(ret);
}

void nv_gvi_kern_bh(
    NV_TASKQUEUE_DATA_T *data
)
{
    nv_state_t *nv;
    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);
    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;
    nv  = NV_STATE_PTR(nvl);

    rm_gvi_bh(nvl->isr_bh_sp, nv);
}

#if defined(NV_PM_SUPPORT_DEVICE_DRIVER_MODEL)

int nv_gvi_kern_suspend(
    struct pci_dev *dev,
    pm_message_t state
)
{
    nv_state_t *nv;
    nv_linux_state_t *lnv = NULL;
    int status = RM_OK;
    nv_stack_t *sp = NULL;

    nv_printf(NV_DBG_INFO, "NVGVI: Begin suspending GVI device!\n");
    lnv = pci_get_drvdata(dev);

    if ((!lnv) || (lnv->dev != dev))
    {
        nv_printf(NV_DBG_WARNINGS, "NVGVI: PM: invalid device!\n");
        return -1;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVGVI: failed to allocate stack!\n");
        return -1;
    }

    nv = NV_STATE_PTR(lnv);

    status = rm_shutdown_gvi_device(sp, nv);
    if (status != 0)
    {
        nv_printf(NV_DBG_ERRORS, "NVGVI: failed to stop gvi!\n");
        goto failed;
    }
        
    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;

    NV_TASKQUEUE_FLUSH();

    status = rm_gvi_suspend(sp, nv);
    if (status != 0)
    {
        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;
        nv_printf(NV_DBG_ERRORS, "NVGVI: failed to suspend gvi!\n");
        goto failed;
    }

    nv_printf(NV_DBG_INFO, "NVGVI: End suspending GVI device!\n");
failed:    
    NV_KMEM_CACHE_FREE_STACK(sp);
    return status;
}

int nv_gvi_kern_resume(
    struct pci_dev *dev
)
{
    nv_state_t *nv;
    nv_linux_state_t *lnv = NULL;
    nv_stack_t *sp = NULL;
    int status = RM_OK;

    nv_printf(NV_DBG_INFO, "NVGVI: Begin resuming GVI device!\n");
    lnv = pci_get_drvdata(dev);

    if ((!lnv) || (lnv->dev != dev))
    {
        nv_printf(NV_DBG_WARNINGS, "NVGVI: PM: invalid device!\n");
        return -1;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVGVI: failed to allocate stack!\n");
        return -1;
    }

    nv = NV_STATE_PTR(lnv);
    status = rm_gvi_resume(sp, nv);
    if (status == RM_OK)
        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;
    NV_KMEM_CACHE_FREE_STACK(sp);
    return status;
}

#endif

````
### File: `nv.c`

````c
/* _NVRM_COPYRIGHT_BEGIN_
 *
 * Copyright 1999-2013 by NVIDIA Corporation.  All rights reserved.  All
 * information contained herein is proprietary and confidential to NVIDIA
 * Corporation.  Any use, reproduction, or disclosure without the written
 * permission of NVIDIA Corporation is prohibited.
 *
 * _NVRM_COPYRIGHT_END_
 */

#include "nv-misc.h"
#include "os-interface.h"
#include "nv-linux.h"
#include "nv-p2p.h"
#include "nv-reg.h"
#include "rmil.h"
#include "nv-pat.h"
#include "nv-time.h"

#if defined(NV_UVM_ENABLE) || defined(NV_UVM_NEXT_ENABLE)
#include "nv_uvm_interface.h"
#endif

#if !defined(NV_VMWARE)
#include "nv-frontend.h"
#endif

/* 
 * The module information macros for Linux single-module builds
 * are present in nv-frontend.c.
 */

#if defined(NV_VMWARE) || (NV_BUILD_MODULE_INSTANCES != 0)
#if defined(MODULE_LICENSE)
MODULE_LICENSE("NVIDIA");
#endif
#if defined(MODULE_INFO)
MODULE_INFO(supported, "external");
#endif
#if defined(MODULE_VERSION)
MODULE_VERSION(NV_VERSION_STRING);
#endif
#ifdef MODULE_ALIAS_CHARDEV_MAJOR
MODULE_ALIAS_CHARDEV_MAJOR(NV_MAJOR_DEVICE_NUMBER);
#endif
#endif

#include "conftest/patches.h"

/*
 * our global state; one per device
 */

static NvU32 num_nv_devices = 0;
NvU32 num_probed_nv_devices = 0;

NvU32 nv_assign_gpu_count = 0;
nv_pci_info_t nv_assign_gpu_pci_info[NV_MAX_DEVICES];

nv_linux_state_t *nv_linux_devices;
static nv_smu_state_t nv_smu_device;

#define NV_STACK_CACHE_STR      (NV_DEV_NAME"_stack_t")
#define NV_PTE_CACHE_STR        (NV_DEV_NAME"_pte_t")

#if defined(NVCPU_X86) || defined(NVCPU_X86_64)
NvU64 __nv_supported_pte_mask = ~_PAGE_NX;
#endif

/*
 * And one for the control device
 */

nv_linux_state_t nv_ctl_device = { { 0 } };
wait_queue_head_t nv_ctl_waitqueue;

#if defined(NV_CHANGE_PAGE_ATTR_BUG_PRESENT)
static const char *__cpgattr_warning = \
    "Your Linux kernel has known problems in its implementation of\n"
    "the change_page_attr() kernel interface.\n\n"
    "The NVIDIA graphics driver will attempt to work around these\n"
    "problems, but system stability may be adversely affected.\n"
    "It is recommended that you update to Linux 2.6.11 (or a newer\n"
    "Linux kernel release).\n";

static const char *__cpgattr_warning_2 = \
    "Your Linux kernel's version and architecture indicate that it\n"
    "may have an implementation of the change_page_attr() kernel\n"
    "kernel interface known to have problems. The NVIDIA graphics\n"
    "driver made an attempt to determine whether your kernel is\n"
    "affected, but could not. It will assume the interface does not\n"
    "work correctly and attempt to employ workarounds.\n"
    "This may adversely affect system stability.\n"
    "It is recommended that you update to Linux 2.6.11 (or a newer\n"
    "Linux kernel release).\n";
#endif

static int nv_mmconfig_failure_detected = 0;
static const char *__mmconfig_warning = \
    "Your current system configuration has known problems when\n"
    "accessing PCI Configuration Space that can lead to accesses\n"
    "to the PCI Configuration Space of the wrong PCI device. This\n"
    "is known to cause instabilities with the NVIDIA graphics driver.\n\n"
    "Please see the MMConfig section in the readme for more information\n"
    "on how to work around this problem.\n";

#if !defined(NV_VMWARE) && \
  (defined(NVCPU_X86) || defined(NVCPU_X86_64))
static int nv_fbdev_failure_detected = 0;
static const char *__fbdev_warning = \
    "Your system is not currently configured to drive a VGA console\n"
    "on the primary VGA device. The NVIDIA Linux graphics driver\n"
    "requires the use of a text-mode VGA console. Use of other console\n"
    "drivers including, but not limited to, vesafb, may result in\n"
    "corruption and stability problems, and is not supported.\n";
#endif

#if defined(NV_SG_MAP_BUFFERS) && defined(NV_NEED_REMAP_CHECK)
unsigned int nv_remap_count;
unsigned int nv_remap_limit;
#endif

#define NV_UPDATE_MEMORY_TYPES_DEFAULT 1

int nv_update_memory_types = NV_UPDATE_MEMORY_TYPES_DEFAULT;

nv_cpu_type_t nv_cpu_type = NV_CPU_TYPE_UNKNOWN;

void *nvidia_p2p_page_t_cache;
static void *nv_pte_t_cache;
void *nv_stack_t_cache;
static nv_stack_t *__nv_init_sp;

/*
 * vGPU specific macro to lock/unlock nv_linux_devices list
 * These macros are enabled only for vGPU module
 * Lock acquisition order while using the nv_linux_devices list
 * 1. LOCK_NV_LINUX_DEVICES()
 * 2. Traverse the list
 *    If the list is traversed to search for an element say nvl,
 *    acquire the nvl->ldata_lock before step 3
 * 3. UNLOCK_NV_LINUX_DEVICES()
 * 4. Release nvl->ldata_lock after any read/write access to the
 *    nvl element is complete
 */
#if defined(NV_VGX_HYPER)
struct semaphore nv_linux_devices_lock;
#define LOCK_NV_LINUX_DEVICES()     down(&nv_linux_devices_lock)
#define UNLOCK_NV_LINUX_DEVICES()   up(&nv_linux_devices_lock)
#else
#define LOCK_NV_LINUX_DEVICES()
#define UNLOCK_NV_LINUX_DEVICES()
#endif

// allow an easy way to convert all debug printfs related to events
// back and forth between 'info' and 'errors'
#if defined(NV_DBG_EVENTS)
#define NV_DBG_EVENTINFO NV_DBG_ERRORS
#else
#define NV_DBG_EVENTINFO NV_DBG_INFO
#endif

//
// Attempt to determine if we are running into the MMCONFIG coherency
// issue and, if so, warn the user and stop attempting to verify
// and correct the BAR values (see NV_CHECK_PCI_CONFIG_SPACE()), so
// that we do not do more harm than good.
//
#define NV_CHECK_MMCONFIG_FAILURE(nv,bar,value)                            \
    {                                                                      \
        nv_linux_state_t *nvl;                                             \
        for (nvl = nv_linux_devices; nvl != NULL;  nvl = nvl->next)        \
        {                                                                  \
            nv_state_t *nv_tmp = NV_STATE_PTR(nvl);                        \
            if (((nv) != nv_tmp) &&                                        \
                (nv_tmp->bars[(bar)].bus_address == (value)))              \
            {                                                              \
                nv_prints(NV_DBG_ERRORS, __mmconfig_warning);              \
                nv_procfs_add_warning("mmconfig", __mmconfig_warning);     \
                nv_mmconfig_failure_detected = 1;                          \
                return;                                                    \
            }                                                              \
        }                                                                  \
    }

static void
verify_pci_bars(
    nv_state_t  *nv,
    void        *dev_handle
)
{
    NvU32 bar, bar_hi, bar_lo;

    //
    // If an MMCONFIG specific failure was detected, skip the
    // PCI BAR verification to avoid overwriting the BAR(s)
    // of a given device with those of this GPU. See above for
    // more information.
    //
    if (nv_mmconfig_failure_detected)
        return;

    for (bar = 0; bar < NV_GPU_NUM_BARS; bar++)
    {
        nv_aperture_t *tmp = &nv->bars[bar];

        bar_lo = bar_hi = 0;
        if (tmp->offset == 0)
            continue;

        os_pci_read_dword(dev_handle, tmp->offset, &bar_lo);

        if ((bar_lo & NVRM_PCICFG_BAR_ADDR_MASK)
                != NvU64_LO32(tmp->bus_address))
        {
            nv_printf(NV_DBG_USERERRORS,
                "NVRM: BAR%u(L) is 0x%08x, will restore to 0x%08llx.\n",
                bar, bar_lo, NvU64_LO32(tmp->bus_address) |
                             (bar_lo & ~NVRM_PCICFG_BAR_ADDR_MASK));

            NV_CHECK_MMCONFIG_FAILURE(nv, bar,
                    (bar_lo & NVRM_PCICFG_BAR_ADDR_MASK));

            os_pci_write_dword(dev_handle, tmp->offset,
                NvU64_LO32(tmp->bus_address));
        }

        if ((bar_lo & NVRM_PCICFG_BAR_MEMTYPE_MASK)
                != NVRM_PCICFG_BAR_MEMTYPE_64BIT)
            continue;

        os_pci_read_dword(dev_handle, (tmp->offset + 4), &bar_hi);

        if (bar_hi != NvU64_HI32(tmp->bus_address))
        {
            nv_printf(NV_DBG_USERERRORS,
                "NVRM: BAR%u(H) is 0x%08x, will restore to 0x%08llx.\n",
                bar, bar_hi, NvU64_HI32(tmp->bus_address));

            os_pci_write_dword(dev_handle, (tmp->offset + 4),
                    NvU64_HI32(tmp->bus_address));
        }
    }
}

void nv_check_pci_config_space(nv_state_t *nv, BOOL check_the_bars)
{
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    unsigned short cmd, flag = 0;

    pci_read_config_word(nvl->dev, PCI_COMMAND, &cmd);
    if (!(cmd & PCI_COMMAND_MASTER))
    {
        nv_printf(NV_DBG_USERERRORS, "NVRM: restoring bus mastering!\n");
        cmd |= PCI_COMMAND_MASTER;
        flag = 1;
    }

    if (!(cmd & PCI_COMMAND_MEMORY))
    {
        nv_printf(NV_DBG_USERERRORS, "NVRM: restoring MEM access!\n");
        cmd |= PCI_COMMAND_MEMORY;
        flag = 1;
    }

    if (cmd & PCI_COMMAND_SERR)
    {
        nv_printf(NV_DBG_USERERRORS, "NVRM: clearing SERR enable bit!\n");
        cmd &= ~PCI_COMMAND_SERR;
        flag = 1;
    }

    if (cmd & PCI_COMMAND_INTX_DISABLE)
    {
        nv_printf(NV_DBG_USERERRORS, "NVRM: clearing INTx disable bit!\n");
        cmd &= ~PCI_COMMAND_INTX_DISABLE;
        flag = 1;
    }

    if (flag)
        pci_write_config_word(nvl->dev, PCI_COMMAND, cmd);

    if (check_the_bars && NV_MAY_SLEEP() && !(nv->flags & NV_FLAG_PASSTHRU))
        verify_pci_bars(nv, nvl->dev);
}

void NV_API_CALL nv_verify_pci_config(
    nv_state_t *nv,
    BOOL        check_the_bars
)
{
    nv_linux_state_t *nvl;
    nv_stack_t *sp;

    if ((nv)->flags & NV_FLAG_USE_BAR0_CFG)
    {
        nvl = NV_GET_NVL_FROM_NV_STATE(nv);
        sp = nvl->pci_cfgchk_sp;

        rm_check_pci_config_space(sp, nv,
                check_the_bars, FALSE, NV_MAY_SLEEP());
    }
    else
        nv_check_pci_config_space(nv, NV_MAY_SLEEP());
}

/***
 *** STATIC functions, only in this file
 ***/

/* nvos_ functions.. do not take a state device parameter  */
static int      nvos_count_devices(nv_stack_t *);

static nv_alloc_t  *nvos_create_alloc(struct pci_dev *, int);
static int          nvos_free_alloc(nv_alloc_t *);

/* lock-related functions that should only be called from this file */
static void nv_lock_init_locks(nv_state_t *nv);


/***
 *** EXPORTS to Linux Kernel
 ***/

static int           nvidia_open           (struct inode *, struct file *);
static int           nvidia_close          (struct inode *, struct file *);
static unsigned int  nvidia_poll           (struct file *, poll_table *);
static int           nvidia_ioctl          (struct inode *, struct file *, unsigned int, unsigned long);
static long          nvidia_unlocked_ioctl (struct file *, unsigned int, unsigned long);
static void          nvidia_isr_bh         (unsigned long);
#if !defined(NV_IRQ_HANDLER_T_PRESENT) || (NV_IRQ_HANDLER_T_ARGUMENT_COUNT == 3)
static irqreturn_t   nvidia_isr            (int, void *, struct pt_regs *);
#else
static irqreturn_t   nvidia_isr            (int, void *);
#endif

static int           nvidia_ctl_open       (struct inode *, struct file *);
static int           nvidia_ctl_close      (struct inode *, struct file *);

static int           nvidia_probe          (struct pci_dev *, const struct pci_device_id *);
static void          nvidia_remove         (struct pci_dev *);
static int           nvidia_smu_probe      (struct pci_dev *);

#if defined(NV_PM_SUPPORT_DEVICE_DRIVER_MODEL)
static int           nvidia_suspend        (struct pci_dev *, pm_message_t);
static int           nvidia_smu_suspend    (void);
static int           nvidia_resume         (struct pci_dev *);
static int           nvidia_smu_resume     (void);
#endif

#if defined(NV_PCI_ERROR_RECOVERY)
static pci_ers_result_t nvidia_pci_error_detected   (struct pci_dev *, enum pci_channel_state);
static pci_ers_result_t nvidia_pci_mmio_enabled     (struct pci_dev *);
#endif

/***
 *** see nv.h for functions exported to other parts of resman
 ***/

static struct pci_device_id nv_pci_table[] = {
    {
        .vendor      = PCI_VENDOR_ID_NVIDIA,
        .device      = PCI_ANY_ID,
        .subvendor   = PCI_ANY_ID,
        .subdevice   = PCI_ANY_ID,
        .class       = (PCI_CLASS_DISPLAY_VGA << 8),
        .class_mask  = ~0
    },
    {
        .vendor      = PCI_VENDOR_ID_NVIDIA,
        .device      = PCI_ANY_ID,
        .subvendor   = PCI_ANY_ID,
        .subdevice   = PCI_ANY_ID,
        .class       = (PCI_CLASS_DISPLAY_3D << 8),
        .class_mask  = ~0
    },
    {
        .vendor      = PCI_VENDOR_ID_NVIDIA,
        .device      = NV_PCI_DEVICE_ID_SMU,
        .subvendor   = PCI_ANY_ID,
        .subdevice   = PCI_ANY_ID,
        .class       = (PCI_CLASS_PROCESSOR_CO << 8), /* SMU device class */
        .class_mask  = ~0
    },
    {
        .vendor      = PCI_VENDOR_ID_NVIDIA,
        .device      = 0x0e00,
        .subvendor   = PCI_ANY_ID,
        .subdevice   = PCI_ANY_ID,
        .class       = (PCI_CLASS_MULTIMEDIA_OTHER << 8),
        .class_mask  = ~0
    },
    { }
};

MODULE_DEVICE_TABLE(pci, nv_pci_table);

#if defined(NV_PCI_ERROR_RECOVERY)
static struct pci_error_handlers nv_pci_error_handlers = {
    .error_detected = nvidia_pci_error_detected,
    .mmio_enabled   = nvidia_pci_mmio_enabled,
};
#endif

static struct pci_driver nv_pci_driver = {
    .name     = NV_DEV_NAME,
    .id_table = nv_pci_table,
    .probe    = nvidia_probe,
#if defined(NV_VGX_HYPER)
    .remove   = nvidia_remove,
#endif
#if defined(NV_PM_SUPPORT_DEVICE_DRIVER_MODEL)
    .suspend  = nvidia_suspend,
    .resume   = nvidia_resume,
#endif
#if defined(NV_PCI_ERROR_RECOVERY)
    .err_handler = &nv_pci_error_handlers,
#endif
};

#if defined(NV_VMWARE)
/* character driver entry points */

static struct file_operations nv_fops = {
    .owner     = THIS_MODULE,
    .poll      = nvidia_poll,
#if defined(NV_FILE_OPERATIONS_HAS_IOCTL)
    .ioctl     = nvidia_ioctl,
#endif
#if defined(NV_FILE_OPERATIONS_HAS_UNLOCKED_IOCTL)
    .unlocked_ioctl = nvidia_unlocked_ioctl,
#endif
    .open      = nvidia_open,
    .release   = nvidia_close,
};
#else
static nvidia_module_t nv_fops = {
    .owner       = THIS_MODULE,
    .module_name = NV_DEV_NAME,
    .open        = nvidia_open,
    .close       = nvidia_close,
    .ioctl       = nvidia_ioctl,
    .mmap        = nvidia_mmap,
    .poll        = nvidia_poll,
};
#endif

#if defined(VM_CHECKER)
/* kernel virtual memory usage/allocation information */
NvU32 vm_usage = 0;
struct mem_track_t *vm_list = NULL;
nv_spinlock_t vm_lock;
#endif

#if defined(KM_CHECKER)
/* kernel logical memory usage/allocation information */
NvU32 km_usage = 0;
struct mem_track_t *km_list = NULL;
nv_spinlock_t km_lock;
#endif


/***
 *** STATIC functions
 ***/

static
nv_alloc_t *nvos_create_alloc(
    struct pci_dev *dev,
    int num_pages
)
{
    nv_alloc_t *at;
    unsigned int pt_size, i;

    NV_KMALLOC(at, sizeof(nv_alloc_t));
    if (at == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate alloc info\n");
        return NULL;
    }

    memset(at, 0, sizeof(nv_alloc_t));

    at->dev = dev;
    pt_size = num_pages *  sizeof(nv_pte_t *);
    if (os_alloc_mem((void **)&at->page_table, pt_size) != RM_OK)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate page table\n");
        NV_KFREE(at, sizeof(nv_alloc_t));
        return NULL;
    }

    memset(at->page_table, 0, pt_size);
    at->num_pages = num_pages;
    NV_ATOMIC_SET(at->usage_count, 0);

    for (i = 0; i < at->num_pages; i++)
    {
        NV_KMEM_CACHE_ALLOC(at->page_table[i], nv_pte_t_cache, nv_pte_t);
        if (at->page_table[i] == NULL)
        {
            nv_printf(NV_DBG_ERRORS,
                      "NVRM: failed to allocate page table entry\n");
            nvos_free_alloc(at);
            return NULL;
        }
        memset(at->page_table[i], 0, sizeof(nv_pte_t));
    }

    at->pid = os_get_current_process();

    return at;
}

static
int nvos_free_alloc(
    nv_alloc_t *at
)
{
    unsigned int i;

    if (at == NULL)
        return -1;

    if (NV_ATOMIC_READ(at->usage_count))
        return 1;

    for (i = 0; i < at->num_pages; i++)
    {
        if (at->page_table[i] != NULL)
            NV_KMEM_CACHE_FREE(at->page_table[i], nv_pte_t, nv_pte_t_cache);
    }
    os_free_mem(at->page_table);

    NV_KFREE(at, sizeof(nv_alloc_t));

    return 0;
}

NvU8 nv_find_pci_capability(struct pci_dev *dev, NvU8 capability)
{
    u16 status;
    u8  cap_ptr, cap_id;

    pci_read_config_word(dev, PCI_STATUS, &status);
    status &= PCI_STATUS_CAP_LIST;
    if (!status)
        return 0;

    switch (dev->hdr_type) {
        case PCI_HEADER_TYPE_NORMAL:
        case PCI_HEADER_TYPE_BRIDGE:
            pci_read_config_byte(dev, PCI_CAPABILITY_LIST, &cap_ptr);
            break;
        default:
            return 0;
    }

    do {
        cap_ptr &= 0xfc;
        pci_read_config_byte(dev, cap_ptr + PCI_CAP_LIST_ID, &cap_id);
        if (cap_id == capability)
            return cap_ptr;
        pci_read_config_byte(dev, cap_ptr + PCI_CAP_LIST_NEXT, &cap_ptr);
    } while (cap_ptr && cap_id != 0xff);

    return 0;
}

#if defined(NV_CHANGE_PAGE_ATTR_BUG_PRESENT)
/*
 * nv_verify_cpa_interface() - determine if the change_page_attr() large page
 * management accounting bug known to exist in early Linux/x86-64 kernels
 * is present in this kernel.
 *
 * There's really no good way to determine if change_page_attr() is working
 * correctly. We can't reliably use change_page_attr() on Linux/x86-64 2.6
 * kernels < 2.6.11: if we run into the accounting bug, the Linux kernel will
 * trigger a BUG() if we attempt to restore the WB memory type of a page
 * originally part of a large page.
 *
 * So if we can successfully allocate such a page, change its memory type to
 * UC and check if the accounting was done correctly, we can determine if
 * the change_page_attr() interface can be used safely.
 *
 * Return values:
 *    0 - test passed, the change_page_attr() interface works
 *    1 - test failed, the status is unclear
 *   -1 - test failed, the change_page_attr() interface is broken
 */

static inline pte_t *check_large_page(unsigned long vaddr)
{
    pgd_t *pgd = NULL;
    pmd_t *pmd = NULL;

    pgd = NV_PGD_OFFSET(vaddr, 1, NULL);
    if (!NV_PGD_PRESENT(pgd))
        return NULL;

    pmd = NV_PMD_OFFSET(vaddr, pgd);
    if (!pmd || pmd_none(*pmd))
        return NULL;

    if (!pmd_large(*pmd))
        return NULL;

    return (pte_t *) pmd;
}

#define CPA_FIXED_MAX_ALLOCS 500

int nv_verify_cpa_interface(void)
{
    unsigned int i, size;
    unsigned long large_page = 0;
    unsigned long *vaddr_list;
    size = sizeof(unsigned long) * CPA_FIXED_MAX_ALLOCS;

    NV_KMALLOC(vaddr_list, size);
    if (!vaddr_list)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: nv_verify_cpa_interface: failed to allocate "
            "page table\n");
        return 1;
    }

    memset(vaddr_list, 0, size);

    /* try to track down an allocation from a 2M page. */
    for (i = 0; i < CPA_FIXED_MAX_ALLOCS; i++)
    {
        vaddr_list[i] =  __get_free_page(GFP_KERNEL);
        if (!vaddr_list[i])
            continue;

#if defined(_PAGE_NX)
        if ((pgprot_val(PAGE_KERNEL) & _PAGE_NX) &&
                virt_to_phys((void *)vaddr_list[i]) < 0x400000)
            continue;
#endif

        if (check_large_page(vaddr_list[i]) != NULL)
        {
            large_page = vaddr_list[i];
            vaddr_list[i] = 0;
            break;
        }
    }

    for (i = 0; i < CPA_FIXED_MAX_ALLOCS; i++)
    {
        if (vaddr_list[i])
            free_page(vaddr_list[i]);
    }
    NV_KFREE(vaddr_list, size);

    if (large_page)
    {
        struct page *page = virt_to_page(large_page);
        struct page *kpte_page;
        pte_t *kpte;
        unsigned long kpte_val;
        pgprot_t prot;

        // lookup a pointer to our pte
        kpte = check_large_page(large_page);
        kpte_val = pte_val(*kpte);
        kpte_page = virt_to_page(((unsigned long)kpte) & PAGE_MASK);

        prot = PAGE_KERNEL_NOCACHE;
        pgprot_val(prot) &= __nv_supported_pte_mask;

        // this should split the large page
        change_page_attr(page, 1, prot);

        // broken kernels may get confused after splitting the page and
        // restore the page before returning to us. detect that case.
        if (((pte_val(*kpte) & ~_PAGE_NX) == kpte_val) &&
            (pte_val(*kpte) & _PAGE_PSE))
        {
            if ((pte_val(*kpte) & _PAGE_NX) &&
                    (__nv_supported_pte_mask & _PAGE_NX) == 0)
                clear_bit(_PAGE_BIT_NX, kpte);
            // don't change the page back, as it's already been reverted
            put_page(kpte_page);
            free_page(large_page);
            return -1;  // yep, we're broken
        }

        // ok, now see if our bookkeeping is broken
        if (page_count(kpte_page) != 0)
            return -1;  // yep, we're broken

        prot = PAGE_KERNEL;
        pgprot_val(prot) &= __nv_supported_pte_mask;

        // everything's ok!
        change_page_attr(page, 1, prot);
        free_page(large_page);
        return 0;
    }

    return 1;
}
#endif /* defined(NV_CHANGE_PAGE_ATTR_BUG_PRESENT) */

int __init nvidia_init_module(void)
{
    RM_STATUS status;
    int rc;
    NvU32 count, data, i;
    nv_state_t *nv = NV_STATE_PTR(&nv_ctl_device);
    nv_stack_t *sp = NULL;
    nv_linux_state_t *nvl;
    nv_smu_state_t *nv_smu = &nv_smu_device;

#ifdef CONFIG_X86_KERNEL_IBT
    if (cpu_feature_enabled(X86_FEATURE_IBT)) {
        printk(KERN_ERR "NVRM: This NVIDIA driver version is incompatible with IBT. Try booting with ibt=off.");
        return -EINVAL;
    }
#endif

    if (NV_BUILD_MODULE_INSTANCES != 0)
    {
        nv_printf(NV_DBG_INFO, "NVRM: nvidia module instance %d\n", 
                  NV_MODULE_INSTANCE);
    }

    nv_user_map_init();

    rc = nv_heap_create();
    if (rc < 0)
    {
        goto failed4;
    }

    rc = nv_mem_pool_create();
    if (rc < 0)
    {
        goto failed4;
    }

#if defined(NV_LINUX_NVMAP_H_PRESENT) && defined(HAVE_NV_ANDROID)
    status = nv_nvmap_create_client();
    if (RM_OK != status)
    {
        rc = -EIO;
        goto failed4;
    }
#endif

#if defined(VM_CHECKER)
    NV_SPIN_LOCK_INIT(&vm_lock);
#endif
#if defined(KM_CHECKER)
    NV_SPIN_LOCK_INIT(&km_lock);
#endif

    NV_KMEM_CACHE_CREATE(nv_stack_t_cache, NV_STACK_CACHE_STR, nv_stack_t);
    if (nv_stack_t_cache == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: stack cache allocation failed!\n");
        rc = -ENOMEM;
        goto failed4;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        rc = -ENOMEM;
        goto failed4;
    }

    if (!rm_init_rm(sp))
    {
        NV_KMEM_CACHE_FREE_STACK(sp);
        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);
        nv_printf(NV_DBG_ERRORS, "NVRM: rm_init_rm() failed!\n");
        return -EIO;
    }

    count = nvos_count_devices(sp);
    if (count == 0)
    {
        if (NV_IS_ASSIGN_GPU_PCI_INFO_SPECIFIED())
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: The requested GPU assignments are invalid. Please ensure\n"
                "NVRM: that the GPUs you wish to assign to this kernel module\n"
                "NVRM: are present and available.\n");
        }
        else
        {
            nv_printf(NV_DBG_ERRORS, "NVRM: No NVIDIA graphics adapter found!\n");
        }
        rc = -ENODEV;
        goto failed5;
    }

    nv_linux_devices = NULL;
#if defined(NV_VGX_HYPER)
    NV_INIT_MUTEX(&nv_linux_devices_lock);
#endif

    memset(&nv_smu_device, 0, sizeof(nv_smu_state_t));

    rc = nv_register_chrdev((void *)&nv_fops);
    if (rc < 0)
        goto failed5;

    /* create /proc/driver/nvidia/... */
    rc = nv_register_procfs();
    if (rc < 0)
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to register procfs!\n");

    if (pci_register_driver(&nv_pci_driver) < 0)
    {
        rc = -ENODEV;
        nv_printf(NV_DBG_ERRORS, "NVRM: No NVIDIA graphics adapter found!\n");
        goto failed4;
    }

    if (nv_drm_init(&nv_pci_driver) < 0)
    {
        rc = -ENODEV;
        nv_printf(NV_DBG_ERRORS, "NVRM: DRM init failed\n");
        goto failed3;
    }

    if (nv_smu->handle != NULL)
    {
        /* init SMU functionality */
        rm_init_smu(sp, nv_smu);
    }

    if (num_probed_nv_devices != count)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: The NVIDIA probe routine was not called for %d device(s).\n",
            count - num_probed_nv_devices);
        nv_printf(NV_DBG_ERRORS,
            "NVRM: This can occur when a driver such as: \n"
            "NVRM: nouveau, rivafb, nvidiafb or rivatv "
#if (NV_BUILD_MODULE_INSTANCES != 0)
            "NVRM: or another NVIDIA kernel module "
#endif
            "\nNVRM: was loaded and obtained ownership of the NVIDIA device(s).\n");
        nv_printf(NV_DBG_ERRORS,
            "NVRM: Try unloading the conflicting kernel module (and/or\n"
            "NVRM: reconfigure your kernel without the conflicting\n"
            "NVRM: driver(s)), then try loading the NVIDIA kernel module\n"
            "NVRM: again.\n");
    }

    if (num_probed_nv_devices == 0)
    {
        rc = -ENODEV;
        nv_printf(NV_DBG_ERRORS, "NVRM: No NVIDIA graphics adapter probed!\n");
        goto failed2;
    }

    if (num_probed_nv_devices != num_nv_devices)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: The NVIDIA probe routine failed for %d device(s).\n",
            num_probed_nv_devices - num_nv_devices);
    }

    if (num_nv_devices == 0)
    {
        rc = -ENODEV;
        nv_printf(NV_DBG_ERRORS,
            "NVRM: None of the NVIDIA graphics adapters were initialized!\n");
        goto failed2;
    }

    nv_printf(NV_DBG_ERRORS, "NVRM: loading %s\n", pNVRM_ID);

    for (i = 0; __nv_patches[i].short_description; i++)
    {
        if (i == 0)
            nv_printf(NV_DBG_ERRORS, "NVRM: Applied patches:\n");

        // Report patches via one-based, rather than zero-based numbering:
        nv_printf(NV_DBG_ERRORS,
            "NVRM:    Patch #%d: %s\n", i + 1, __nv_patches[i].short_description);
    }

    // init the nvidia control device
    nv->os_state = (void *) &nv_ctl_device;
    nv_lock_init_locks(nv);

    NV_KMEM_CACHE_CREATE(nv_pte_t_cache, NV_PTE_CACHE_STR, nv_pte_t);
    if (nv_pte_t_cache == NULL)
    {
        rc = -ENOMEM;
        nv_printf(NV_DBG_ERRORS, "NVRM: pte cache allocation failed\n");
        goto failed;
    }

    if (NV_BUILD_MODULE_INSTANCES == 0)
    {
        NV_KMEM_CACHE_CREATE(nvidia_p2p_page_t_cache, "nvidia_p2p_page_t",
                             nvidia_p2p_page_t);
        if (nvidia_p2p_page_t_cache == NULL)
        {
            rc = -ENOMEM;
            nv_printf(NV_DBG_ERRORS, 
                      "NVRM: p2p page cache allocation failed\n");
            goto failed;
        }
    }

#if defined(NV_SG_MAP_BUFFERS) && defined(NV_NEED_REMAP_CHECK)
    rm_read_registry_dword(sp, nv, "NVreg", "RemapLimit", &nv_remap_limit);

    // allow an override, but use default if no override
    if (nv_remap_limit == 0)
        nv_remap_limit = NV_REMAP_LIMIT_DEFAULT;

    nv_remap_count = 0;
#endif

#if !defined(NV_VMWARE) && \
  (defined(NVCPU_X86_64) || (defined(NVCPU_X86) && defined(CONFIG_X86_PAE)))
    if (boot_cpu_has(X86_FEATURE_NX))
    {
        NvU32 __eax, __edx;
        NV_READ_MSR(MSR_EFER, __eax, __edx);
        if ((__eax & EFER_NX) != 0)
            __nv_supported_pte_mask |= _PAGE_NX;
    }
    if (_PAGE_NX != ((NvU64)1<<63))
    {
        /*
         * Make sure we don't strip software no-execute
         * bits from PAGE_KERNEL(_NOCACHE) before calling
         * change_page_attr().
         */
        __nv_supported_pte_mask |= _PAGE_NX;
    }
#endif

    /*
     * Give users an opportunity to disable the driver's use of
     * the change_page_attr(), set_pages_{uc,wb}() and set_memory_{uc,wb}() kernel
     * interfaces.
     */
    status = rm_read_registry_dword(sp, nv,
            "NVreg", NV_REG_UPDATE_MEMORY_TYPES, &data);
    if ((status == RM_OK) && ((int)data != ~0))
    {
        nv_update_memory_types = data;
    }

#if defined(NV_CHANGE_PAGE_ATTR_BUG_PRESENT)
    /*
     * Unless we explicitely detect that the change_page_attr()
     * inteface is fixed, disable usage of the interface on
     * this kernel. Notify the user of this problem using the
     * driver's /proc warnings interface (read by the installer
     * and the bug report script).
     */
    else
    {
        rc = nv_verify_cpa_interface();
        if (rc < 0)
        {
            nv_prints(NV_DBG_ERRORS, __cpgattr_warning);
            nv_procfs_add_warning("change_page_attr", __cpgattr_warning);
            nv_update_memory_types = 0;
        }
        else if (rc != 0)
        {
            nv_prints(NV_DBG_ERRORS, __cpgattr_warning_2);
            nv_procfs_add_warning("change_page_attr", __cpgattr_warning_2);
            nv_update_memory_types = 0;
        }
    }
#endif /* defined(NV_CHANGE_PAGE_ATTR_BUG_PRESENT) */

#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \
  !defined(NV_FILE_OPERATIONS_HAS_COMPAT_IOCTL)
    rm_register_compatible_ioctls(sp);
#endif

    rc = nv_init_pat_support(sp);
    if (rc < 0)
        goto failed;

    __nv_init_sp = sp;

    for (nvl = nv_linux_devices; nvl != NULL;  nvl = nvl->next)
    {
#if defined(NV_PM_VT_SWITCH_REQUIRED_PRESENT)
        pm_vt_switch_required(&nvl->dev->dev, NV_TRUE);
#endif
    }
    return 0;

failed:
    if (nvidia_p2p_page_t_cache != NULL)
        NV_KMEM_CACHE_DESTROY(nvidia_p2p_page_t_cache);

    if (nv_pte_t_cache != NULL)
        NV_KMEM_CACHE_DESTROY(nv_pte_t_cache);

    nv_unregister_chrdev((void *)&nv_fops);

failed2:
    while (nv_linux_devices != NULL)
    {
        nv_linux_state_t *tmp;
        if (nv_linux_devices->dev)
        {
            struct pci_dev *dev = nv_linux_devices->dev;
            release_mem_region(NV_PCI_RESOURCE_START(dev, NV_GPU_BAR_INDEX_REGS),
                               NV_PCI_RESOURCE_SIZE(dev, NV_GPU_BAR_INDEX_REGS));
            NV_PCI_DISABLE_DEVICE(dev);
            pci_set_drvdata(dev, NULL);
        }
        tmp = nv_linux_devices;
        nv_linux_devices = nv_linux_devices->next;
        NV_KFREE(tmp, sizeof(nv_linux_state_t));
    }

    nv_drm_exit(&nv_pci_driver);

failed3:
    if (nv_smu->handle != NULL)
    {
        struct pci_dev *dev = nv_smu->handle;
        rm_shutdown_smu(sp, nv_smu);
        release_mem_region(NV_PCI_RESOURCE_START(dev, 0),
                           NV_PCI_RESOURCE_SIZE(dev, 0));
        pci_disable_device(dev);
        pci_set_drvdata(dev, NULL);
        memset(&nv_smu_device, 0, sizeof(nv_smu_state_t));
    }

    pci_unregister_driver(&nv_pci_driver);

    nv_unregister_procfs();

failed5:
    rm_shutdown_rm(sp);

    NV_KMEM_CACHE_FREE_STACK(sp);
    NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);

failed4:
    nv_mem_pool_destroy();
    nv_heap_destroy();

    return rc;
}

void nvidia_exit_module(void)
{
    nv_smu_state_t *nv_smu = &nv_smu_device;
    nv_stack_t *sp = __nv_init_sp;
    struct pci_dev *dev;

    nv_printf(NV_DBG_INFO, "NVRM: nvidia_exit_module\n");

    nv_drm_exit(&nv_pci_driver);

    if ((dev = (struct pci_dev *)(nv_smu->handle)) != NULL)
    {
        rm_shutdown_smu(sp, nv_smu);
        release_mem_region(NV_PCI_RESOURCE_START(dev, 0),
                           NV_PCI_RESOURCE_SIZE(dev, 0));
        pci_disable_device(dev);
        pci_set_drvdata(dev, NULL);
        memset(&nv_smu_device, 0, sizeof(nv_smu_state_t));
    }

    while (nv_linux_devices != NULL)
    {
        nv_linux_state_t *next = nv_linux_devices->next;

        if ((dev = nv_linux_devices->dev) != NULL)
        {
#if defined(NV_PM_VT_SWITCH_REQUIRED_PRESENT)
            pm_vt_switch_unregister(&dev->dev);
#endif
            nvidia_remove(dev);
        }
        nv_linux_devices = next;
    }

    pci_unregister_driver(&nv_pci_driver);

    /* remove /proc/driver/nvidia/... */
    nv_unregister_procfs();

    nv_unregister_chrdev((void *)&nv_fops);

#if defined(NV_LINUX_NVMAP_H_PRESENT) && defined(HAVE_NV_ANDROID)
    nv_nvmap_destroy_client();
#endif
    // Shutdown the resource manager
    rm_shutdown_rm(sp);

#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \
  !defined(NV_FILE_OPERATIONS_HAS_COMPAT_IOCTL)
    rm_unregister_compatible_ioctls(sp);
#endif

    nv_teardown_pat_support();

#if defined(NV_ENABLE_MEM_TRACKING)
#if defined(VM_CHECKER)
    if (vm_usage != 0)
    {
        nv_list_mem("VM", vm_list);
        nv_printf(NV_DBG_ERRORS,
            "NVRM: final VM memory usage: 0x%x bytes\n", vm_usage);
    }
#endif
#if defined(KM_CHECKER)
    if (km_usage != 0)
    {
        nv_list_mem("KM", km_list);
        nv_printf(NV_DBG_ERRORS,
            "NVRM: final KM memory usage: 0x%x bytes\n", km_usage);
    }
#endif
#if defined(NV_SG_MAP_BUFFERS) && defined(NV_NEED_REMAP_CHECK)
    if (nv_remap_count != 0)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: final SG memory usage: 0x%x bytes\n", nv_remap_count);
    }
#endif
#endif /* NV_ENABLE_MEM_TRACKING */

    if (NV_BUILD_MODULE_INSTANCES == 0)
    {
        NV_KMEM_CACHE_DESTROY(nvidia_p2p_page_t_cache);
    }
    NV_KMEM_CACHE_DESTROY(nv_pte_t_cache);

    NV_KMEM_CACHE_FREE_STACK(sp);
    NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);

    nv_mem_pool_destroy();
    nv_heap_destroy();
}


/* 
 * Module entry and exit functions for Linux single-module builds
 * are present in nv-frontend.c.
 */

#if defined(NV_VMWARE) || (NV_BUILD_MODULE_INSTANCES != 0)
module_init(nvidia_init_module);
module_exit(nvidia_exit_module);
#endif

void *nv_alloc_file_private(void)
{
    nv_file_private_t *nvfp;
    unsigned int i;

    NV_KMALLOC(nvfp, sizeof(nv_file_private_t));
    if (!nvfp)
        return NULL;

    memset(nvfp, 0, sizeof(nv_file_private_t));

    for (i = 0; i < NV_FOPS_STACK_INDEX_COUNT; ++i)
    {
        NV_INIT_MUTEX(&nvfp->fops_sp_lock[i]);
    }
    init_waitqueue_head(&nvfp->waitqueue);
    NV_SPIN_LOCK_INIT(&nvfp->fp_lock);

    return nvfp;
}

void nv_free_file_private(nv_file_private_t *nvfp)
{
    nvidia_event_t *nvet;

    if (nvfp == NULL)
        return;

    for (nvet = nvfp->event_head; nvet != NULL; nvet = nvfp->event_head)
    {
        nvfp->event_head = nvfp->event_head->next;
        NV_KFREE(nvet, sizeof(nvidia_event_t));
    }
    NV_KFREE(nvfp, sizeof(nv_file_private_t));
}


/*
** nvidia_open
**
** nv driver open entry point.  Sessions are created here.
*/
static int
nvidia_open(
    struct inode *inode,
    struct file *file
)
{
    nv_state_t *nv = NULL;
    nv_linux_state_t *nvl = NULL;
    NvU32 minor_num;
    int rc = 0;
    nv_file_private_t *nvfp = NULL;
    nv_stack_t *sp = NULL;
#if defined(NV_LINUX_PCIE_MSI_SUPPORTED)
    NvU32 msi_config = 0;
#endif
#if defined(NV_UVM_ENABLE) || defined(NV_UVM_NEXT_ENABLE)
    NvU8 *uuid;    
#endif
    unsigned int i;
    unsigned int k;

    nv_printf(NV_DBG_INFO, "NVRM: nvidia_open...\n");

    nvfp = nv_alloc_file_private();
    if (nvfp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate file private!\n");
        return -ENOMEM;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_free_file_private(nvfp);
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return -ENOMEM;
    }

    for (i = 0; i < NV_FOPS_STACK_INDEX_COUNT; ++i)
    {
        NV_KMEM_CACHE_ALLOC_STACK(nvfp->fops_sp[i]);
        if (nvfp->fops_sp[i] == NULL)
        {
            NV_KMEM_CACHE_FREE_STACK(sp);
            for (k = 0; k < i; ++k)
            {
                NV_KMEM_CACHE_FREE_STACK(nvfp->fops_sp[k]);
            }
            nv_free_file_private(nvfp);
            nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack[%d]\n", i);
            return -ENOMEM;
        }
    }

    /* what device are we talking about? */
    minor_num = NV_DEVICE_MINOR_NUMBER(inode);

    nvfp->minor_num = minor_num;

    NV_SET_FILE_PRIVATE(file, nvfp);
    nvfp->sp = sp;

    /* for control device, just jump to its open routine */
    /* after setting up the private data */
    if (NV_IS_CONTROL_DEVICE(inode))
    {
        rc = nvidia_ctl_open(inode, file);
        if (rc != 0)
            goto failed2;
        return rc;
    }

    LOCK_NV_LINUX_DEVICES();
    nvl = nv_linux_devices;
    while (nvl != NULL)
    {
        if (nvl->minor_num == minor_num)
            break;
        nvl = nvl->next;
    }

    if (nvl == NULL)
    {
        UNLOCK_NV_LINUX_DEVICES();
        rc = -ENODEV;
        goto failed2;
    }

    nv = NV_STATE_PTR(nvl);

    down(&nvl->ldata_lock);

    UNLOCK_NV_LINUX_DEVICES();

    if (IS_VGX_HYPER())
    {
        /* fail open if GPU is being unbound */
        if (nv->flags & NV_FLAG_UNBIND_LOCK)
        {
            rc = -ENODEV;
            nv_printf(NV_DBG_ERRORS, "NVRM: nvidia_open on device %04x:%02x:%02x.0"
                      " failed as GPU is locked for unbind operation\n",
                      nv->pci_info.domain, nv->pci_info.bus, nv->pci_info.slot);
            goto failed;
        }
    }

    nv_printf(NV_DBG_INFO, "NVRM: nvidia_open on device "
              "bearing minor number %d\n", minor_num);

    NV_CHECK_PCI_CONFIG_SPACE(sp, nv, TRUE, TRUE, NV_MAY_SLEEP());

    if (unlikely(NV_ATOMIC_READ(nvl->usage_count) >= NV_S32_MAX))
    {
        rc = -EMFILE;
        goto failed;
    }

    nvfp->nvptr = nvl;

    /*
     * map the memory and allocate isr on first open
     */

    if ( ! (nv->flags & NV_FLAG_OPEN))
    {
        if (nv->pci_info.device_id == 0)
        {
            nv_printf(NV_DBG_ERRORS, "NVRM: open of nonexistent "
                      "device bearing minor number %d\n", minor_num);
            rc = -ENXIO;
            goto failed;
        }

        if (!(nv->flags & NV_FLAG_PERSISTENT_SW_STATE))
        {
            NV_KMEM_CACHE_ALLOC_STACK(nvl->isr_sp);
            if (nvl->isr_sp == NULL)
            {
                rc = -ENOMEM;
                nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
                goto failed;
            }

            NV_KMEM_CACHE_ALLOC_STACK(nvl->pci_cfgchk_sp);
            if (nvl->pci_cfgchk_sp == NULL)
            {
                rc = -ENOMEM;
                nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
                goto failed;
            }

            NV_KMEM_CACHE_ALLOC_STACK(nvl->isr_bh_sp);
            if (nvl->isr_bh_sp == NULL)
            {
                rc = -ENOMEM;
                nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
                goto failed;
            }

            NV_KMEM_CACHE_ALLOC_STACK(nvl->timer_sp);
            if (nvl->timer_sp == NULL)
            {
                rc = -ENOMEM;
                nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
                goto failed;
            }
        }

#if defined(NV_LINUX_PCIE_MSI_SUPPORTED)
        if (!NV_IS_GVI_DEVICE(nv))
        {
            if (!(nv->flags & NV_FLAG_PERSISTENT_SW_STATE))
            {
                rm_read_registry_dword(sp, nv, "NVreg", NV_REG_ENABLE_MSI,
                                       &msi_config);
                if ((msi_config == 1) &&
                        (nv_find_pci_capability(nvl->dev, PCI_CAP_ID_MSI)))
                {
                    rc = pci_enable_msi(nvl->dev);
                    if (rc == 0)
                    {
                        nv->interrupt_line = nvl->dev->irq;
                        nv->flags |= NV_FLAG_USES_MSI;
                    }
                    else
                    {
                        nv->flags &= ~NV_FLAG_USES_MSI;
                        nv_printf(NV_DBG_ERRORS,
                                  "NVRM: failed to enable MSI, \n"
                                  "using PCIe virtual-wire interrupts.\n");
                    }
                }
            }
        }
#endif

        if (NV_IS_GVI_DEVICE(nv))
        {
            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,
                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);
            if (rc == 0)
            {
                nvl->work.data = (void *)nvl;
                NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,
                                  (void *)&nvl->work);
                rm_init_gvi_device(sp, nv);
                goto done;
            }
        }
        else
        {
            rc = 0;
            if (!(nv->flags & NV_FLAG_PERSISTENT_SW_STATE))
            {
                rc = request_irq(nv->interrupt_line, nvidia_isr, IRQF_SHARED,
                                 NV_DEV_NAME, (void *)nvl);
            }
        }
        if (rc != 0)
        {
            if ((nv->interrupt_line != 0) && (rc == -EBUSY))
            {
                nv_printf(NV_DBG_ERRORS,
                    "NVRM: Tried to get IRQ %d, but another driver\n",
                    (unsigned int) nv->interrupt_line);
                nv_printf(NV_DBG_ERRORS, "NVRM: has it and is not sharing it.\n");
                nv_printf(NV_DBG_ERRORS, "NVRM: You may want to verify that no audio driver");
                nv_printf(NV_DBG_ERRORS, " is using the IRQ.\n");
            }
            nv_printf(NV_DBG_ERRORS, "NVRM: request_irq() failed (%d)\n", rc);
            goto failed;
        }

        if (!(nv->flags & NV_FLAG_PERSISTENT_SW_STATE))
        {
            tasklet_init(&nvl->tasklet, nvidia_isr_bh, (NvUPtr)NV_STATE_PTR(nvl));
        }

        if (!rm_init_adapter(sp, nv))
        {
            if (!(nv->flags & NV_FLAG_PERSISTENT_SW_STATE))
            {
                tasklet_kill(&nvl->tasklet);
            }
            free_irq(nv->interrupt_line, (void *) nvl);
            nv_printf(NV_DBG_ERRORS, "NVRM: rm_init_adapter failed "
                      "for device bearing minor number %d\n", minor_num);
            rc = -EIO;
            goto failed;
        }

#if defined(NV_UVM_ENABLE) || defined(NV_UVM_NEXT_ENABLE)
        if (!NV_IS_GVI_DEVICE(nv))
        {
            if (rm_get_gpu_uuid_raw(sp, nv, &uuid, NULL) == RM_OK)
            {
                nv_uvm_notify_start_device(uuid);
                os_free_mem(uuid);
            }
        }
#endif
#if !defined(NV_VMWARE) && \
  (defined(NVCPU_X86) || defined(NVCPU_X86_64))
#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 20, 0)
        const struct screen_info *si = &sysfb_primary_display.screen;
#else
        const struct screen_info *si = &screen_info;
#endif
        if (nv->primary_vga && (si->orig_video_isVGA != 0x01))
        {
            if (!nv_fbdev_failure_detected)
            {
                nv_prints(NV_DBG_ERRORS, __fbdev_warning);
                nv_procfs_add_warning("fbdev", __fbdev_warning);
            }
            nv_fbdev_failure_detected = 1;
        }
#endif

done:
        nv->flags |= NV_FLAG_OPEN;
    }

    NV_ATOMIC_INC(nvl->usage_count);

failed:
    if (rc != 0)
    {
#if defined(NV_LINUX_PCIE_MSI_SUPPORTED)
        if (nv->flags & NV_FLAG_USES_MSI)
        {
            nv->flags &= ~NV_FLAG_USES_MSI;
            NV_PCI_DISABLE_MSI(nvl->dev);
        }
#endif
        if (nvl->timer_sp != NULL)
            NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);
        if (nvl->isr_bh_sp != NULL)
            NV_KMEM_CACHE_FREE_STACK(nvl->isr_bh_sp);
        if (nvl->pci_cfgchk_sp != NULL)
            NV_KMEM_CACHE_FREE_STACK(nvl->pci_cfgchk_sp);
        if (nvl->isr_sp != NULL)
            NV_KMEM_CACHE_FREE_STACK(nvl->isr_sp);
    }
    up(&nvl->ldata_lock);
failed2:
    if (rc != 0)
    {
        if (nvfp != NULL)
        {
            NV_KMEM_CACHE_FREE_STACK(sp);
            for (i = 0; i < NV_FOPS_STACK_INDEX_COUNT; ++i)
            {
                NV_KMEM_CACHE_FREE_STACK(nvfp->fops_sp[i]);
            }
            nv_free_file_private(nvfp);
            NV_SET_FILE_PRIVATE(file, NULL);
        }
    }

    return rc;
}

/*
** nvidia_close
**
** Master driver close entry point.
*/

static int
nvidia_close(
    struct inode *inode,
    struct file *file
)
{
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_FILEP(file);
    nv_state_t *nv = NV_STATE_PTR(nvl);
    nv_file_private_t *nvfp = NV_GET_FILE_PRIVATE(file);
    nv_stack_t *sp = nvfp->sp;
    unsigned int i;

    NV_CHECK_PCI_CONFIG_SPACE(sp, nv, TRUE, TRUE, NV_MAY_SLEEP());

    /* for control device, just jump to its open routine */
    /* after setting up the private data */
    if (NV_IS_CONTROL_DEVICE(inode))
        return nvidia_ctl_close(inode, file);

    nv_printf(NV_DBG_INFO, "NVRM: nvidia_close on device "
              "bearing minor number %d\n", NV_DEVICE_MINOR_NUMBER(inode));

    rm_free_unused_clients(sp, nv, nvfp);

    down(&nvl->ldata_lock);
    if (NV_ATOMIC_DEC_AND_TEST(nvl->usage_count))
    {
        if (NV_IS_GVI_DEVICE(nv))
        {
            rm_shutdown_gvi_device(sp, nv);
            NV_TASKQUEUE_FLUSH();
            free_irq(nv->interrupt_line, (void *)nvl);
        }
        else
        {
            rm_purge_mmap_contexts(sp, nv, NULL);
#if defined(NV_UVM_ENABLE) || defined(NV_UVM_NEXT_ENABLE)
            {
                NvU8 *uuid;
                // Inform UVM before disabling adapter
                if(rm_get_gpu_uuid_raw(sp, nv, &uuid, NULL) == RM_OK)
                {
                    // this function cannot fail
                    nv_uvm_notify_stop_device(uuid);
                    // get_uuid allocates memory for this call free it here
                    os_free_mem(uuid);
                }
            }
#endif
            if (nv->flags & NV_FLAG_PERSISTENT_SW_STATE)
            {
                rm_disable_adapter(sp, nv);
            }
            else
            {
                NV_SHUTDOWN_ADAPTER(sp, nv, nvl);
            }
        }

        if (!(nv->flags & NV_FLAG_PERSISTENT_SW_STATE))
        {
            NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);
            NV_KMEM_CACHE_FREE_STACK(nvl->isr_bh_sp);
            NV_KMEM_CACHE_FREE_STACK(nvl->pci_cfgchk_sp);
            NV_KMEM_CACHE_FREE_STACK(nvl->isr_sp);
        }

        /* leave INIT flag alone so we don't reinit every time */
        nv->flags &= ~NV_FLAG_OPEN;
    }
    up(&nvl->ldata_lock);

    for (i = 0; i < NV_FOPS_STACK_INDEX_COUNT; ++i)
    {
        NV_KMEM_CACHE_FREE_STACK(nvfp->fops_sp[i]);
    }

    nv_free_file_private(nvfp);
    NV_SET_FILE_PRIVATE(file, NULL);

    NV_KMEM_CACHE_FREE_STACK(sp);

    return 0;
}

static unsigned int
nvidia_poll(
    struct file *file,
    poll_table  *wait
)
{
    unsigned int mask = 0;
    nv_file_private_t *nvfp = NV_GET_FILE_PRIVATE(file);
    unsigned long eflags;

    if ((file->f_flags & O_NONBLOCK) == 0)
        poll_wait(file, &nvfp->waitqueue, wait);

    NV_SPIN_LOCK_IRQSAVE(&nvfp->fp_lock, eflags);

    if ((nvfp->event_head != NULL) || nvfp->event_pending)
    {
        mask = (POLLPRI | POLLIN);
        nvfp->event_pending = FALSE;
    }

    NV_SPIN_UNLOCK_IRQRESTORE(&nvfp->fp_lock, eflags);

    return mask;
}

#define NV_CTL_DEVICE_ONLY(nv)                 \
{                                              \
    if (((nv)->flags & NV_FLAG_CONTROL) == 0)  \
    {                                          \
        status = -EINVAL;                      \
        goto done;                             \
    }                                          \
}

static int
nvidia_ioctl(
    struct inode *inode,
    struct file *file,
    unsigned int cmd,
    unsigned long i_arg)
{
    RM_STATUS rmStatus;
    int status = 0;
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_FILEP(file);
    nv_state_t *nv = NV_STATE_PTR(nvl);
    nv_file_private_t *nvfp = NV_GET_FILE_PRIVATE(file);
    nv_stack_t *sp = NULL;
    nv_ioctl_xfer_t ioc_xfer;
    void *arg_ptr = (void *) i_arg;
    void *arg_copy = NULL;
    size_t arg_size;
    int arg_cmd;

    nv_printf(NV_DBG_INFO, "NVRM: ioctl(0x%x, 0x%x, 0x%x)\n",
        _IOC_NR(cmd), (unsigned int) i_arg, _IOC_SIZE(cmd));

    down(&nvfp->fops_sp_lock[NV_FOPS_STACK_INDEX_IOCTL]);
    sp = nvfp->fops_sp[NV_FOPS_STACK_INDEX_IOCTL];

    NV_CHECK_PCI_CONFIG_SPACE(sp, nv, TRUE, TRUE, NV_MAY_SLEEP());

    arg_size = _IOC_SIZE(cmd);
    arg_cmd  = _IOC_NR(cmd);

    if (arg_cmd == NV_ESC_IOCTL_XFER_CMD)
    {
        if (arg_size != sizeof(nv_ioctl_xfer_t))
        {
            nv_printf(NV_DBG_ERRORS,
                    "NVRM: invalid ioctl XFER structure size!\n");
            status = -EINVAL;
            goto done;
        }

        if (NV_COPY_FROM_USER(&ioc_xfer, arg_ptr, sizeof(ioc_xfer)))
        {
            nv_printf(NV_DBG_ERRORS,
                    "NVRM: failed to copy in ioctl XFER data!\n");
            status = -EFAULT;
            goto done;
        }

        arg_cmd  = ioc_xfer.cmd;
        arg_size = ioc_xfer.size;
        arg_ptr  = NvP64_VALUE(ioc_xfer.ptr);

        if (arg_size > NV_ABSOLUTE_MAX_IOCTL_SIZE)
        {
            nv_printf(NV_DBG_ERRORS, "NVRM: invalid ioctl XFER size!\n");
            status = -EINVAL;
            goto done;
        }
    }

    NV_KMALLOC(arg_copy, arg_size);
    if (arg_copy == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate ioctl memory\n");
        status = -ENOMEM;
        goto done;
    }

    if (NV_COPY_FROM_USER(arg_copy, arg_ptr, arg_size))
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to copy in ioctl data!\n");
        status = -EFAULT;
        goto done;
    }

    switch (arg_cmd)
    {
        /* pass out info about the card */
        case NV_ESC_CARD_INFO:
        {
            nv_ioctl_card_info_t *ci;
            nv_linux_state_t *tnvl;
            nv_ioctl_rm_api_old_version_t *rm_api;

            NV_CTL_DEVICE_ONLY(nv);

            if (arg_size < (sizeof(*ci) * num_nv_devices))
            {
                status = -EINVAL;
                goto done;
            }

            /* the first element of card info passed from the client will have
             * the rm_api_version_magic value to show that the client is new
             * enough to support versioning. If the client is too old to
             * support versioning, our mmap interfaces are probably different
             * enough to cause serious damage.
             * just copy in the one dword to check.
             */
            rm_api = arg_copy;
            switch (rm_api->magic)
            {
                case NV_RM_API_OLD_VERSION_MAGIC_REQ:
                case NV_RM_API_OLD_VERSION_MAGIC_LAX_REQ:
                case NV_RM_API_OLD_VERSION_MAGIC_OVERRIDE_REQ:
                    /* the client is using the old major-minor-patch
                     * API version check; reject it.
                     */
                    nv_printf(NV_DBG_ERRORS,
                              "NVRM: API mismatch: the client has the version %d.%d-%d, but\n"
                              "NVRM: this kernel module has the version %s.  Please\n"
                              "NVRM: make sure that this kernel module and all NVIDIA driver\n"
                              "NVRM: components have the same version.\n",
                              rm_api->major, rm_api->minor, rm_api->patch,
                              NV_VERSION_STRING);
                    status = -EINVAL;
                    goto done;

                case NV_RM_API_OLD_VERSION_MAGIC_IGNORE:
                    /* the client is telling us to ignore the old
                     * version scheme; it will do a version check via
                     * NV_ESC_CHECK_VERSION_STR
                     */
                    break;
                default:
                    nv_printf(NV_DBG_ERRORS,
                        "NVRM: client does not support versioning!!\n");
                    status = -EINVAL;
                    goto done;
            }

            ci = arg_copy;
            memset(ci, 0, arg_size);
            LOCK_NV_LINUX_DEVICES();
            for (tnvl = nv_linux_devices; tnvl != NULL; tnvl = tnvl->next)
            {
                nv_state_t *tnv;
                tnv = NV_STATE_PTR(tnvl);
                if (tnv->pci_info.device_id)
                {
                    ci->flags = NV_IOCTL_CARD_INFO_FLAG_PRESENT;
                    ci->pci_info.domain = tnv->pci_info.domain;
                    ci->pci_info.bus = tnv->pci_info.bus;
                    ci->pci_info.slot = tnv->pci_info.slot;
                    ci->pci_info.vendor_id = tnv->pci_info.vendor_id;
                    ci->pci_info.device_id = tnv->pci_info.device_id;
                    ci->gpu_id = tnv->gpu_id;
                    ci->interrupt_line = tnv->interrupt_line;
                    ci->reg_address = tnv->regs->cpu_address;
                    ci->reg_size = tnv->regs->size;
                    ci->fb_address = tnv->fb->cpu_address;
                    ci->fb_size = tnv->fb->size;
                    ci->minor_number = tnvl->minor_num;
                    ci++;
                }
            }
            UNLOCK_NV_LINUX_DEVICES();
            break;
        }

        case NV_ESC_CHECK_VERSION_STR:
        {
            NV_CTL_DEVICE_ONLY(nv);

            rmStatus = rm_perform_version_check(sp, arg_copy, arg_size);
            status = ((rmStatus == RM_OK) ? 0 : -EINVAL);
            break;
        }

        default:
            rmStatus = rm_ioctl(sp, nv, nvfp, arg_cmd, arg_copy, arg_size);
            status = ((rmStatus == RM_OK) ? 0 : -EINVAL);
            break;
    }

done:
    up(&nvfp->fops_sp_lock[NV_FOPS_STACK_INDEX_IOCTL]);

    if (arg_copy != NULL)
    {
        if (status != -EFAULT)
        {
            if (NV_COPY_TO_USER(arg_ptr, arg_copy, arg_size))
            {
                nv_printf(NV_DBG_ERRORS, "NVRM: failed to copy out ioctl data\n");
                status = -EFAULT;
            }
        }
        NV_KFREE(arg_copy, arg_size);
    }

    return status;
}

static long
nvidia_unlocked_ioctl(
    struct file *file,
    unsigned int cmd,
    unsigned long i_arg
)
{
    return nvidia_ioctl(NV_FILE_INODE(file), file, cmd, i_arg);
}

/*
 * driver receives an interrupt
 *    if someone waiting, then hand it off.
 */
static irqreturn_t
nvidia_isr(
    int   irq,
    void *arg
#if !defined(NV_IRQ_HANDLER_T_PRESENT) || (NV_IRQ_HANDLER_T_ARGUMENT_COUNT == 3)
    ,struct pt_regs *regs
#endif
)
{
    nv_linux_state_t *nvl = (void *) arg;
    nv_state_t *nv = NV_STATE_PTR(nvl);
    NvU32 need_to_run_bottom_half = 0;
    BOOL rm_handled = FALSE,  uvm_handled = FALSE;

#if defined (NV_UVM_NEXT_ENABLE)
    //
    // Returns RM_OK if the UVM driver handled the interrupt
    // Returns RM_ERR_NO_INTR_PENDING if the interrupt is not for the UVM driver
    //
    if (nv_uvm_event_interrupt() == RM_OK)
        uvm_handled = TRUE;
#endif

    rm_handled = rm_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);
    if (need_to_run_bottom_half)
    {
        tasklet_schedule(&nvl->tasklet);
    }

    return IRQ_RETVAL(rm_handled || uvm_handled);
}

static void
nvidia_isr_bh(
    unsigned long data
)
{
    nv_state_t *nv = (nv_state_t *) data;
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);

    NV_CHECK_PCI_CONFIG_SPACE(nvl->isr_bh_sp, nv, TRUE, FALSE, FALSE);
    rm_isr_bh(nvl->isr_bh_sp, nv);
}

static void
_nvidia_rc_timer_internal(
    nv_linux_state_t *nvl
)
{
    nv_state_t *nv = NV_STATE_PTR(nvl);

    NV_CHECK_PCI_CONFIG_SPACE(nvl->timer_sp, nv, TRUE, TRUE, FALSE);

    if (rm_run_rc_callback(nvl->timer_sp, nv) == RM_OK)
        mod_timer(&nvl->rc_timer, jiffies + HZ);  /* set another timeout in 1 second */
}

static void
nvidia_rc_timer_with_timer_list(
    struct timer_list *timer
)
{
    nv_linux_state_t *nvl = container_of(timer, nv_linux_state_t, rc_timer);
    _nvidia_rc_timer_internal(nvl);
}

static void
nvidia_rc_timer_with_anon_data(
    unsigned long data
)
{
    nv_linux_state_t *nvl = (nv_linux_state_t *) data;
    _nvidia_rc_timer_internal(nvl);
}

/*
** nvidia_ctl_open
**
** nv control driver open entry point.  Sessions are created here.
*/
static int
nvidia_ctl_open(
    struct inode *inode,
    struct file *file
)
{
    nv_linux_state_t *nvl = &nv_ctl_device;
    nv_state_t *nv = NV_STATE_PTR(nvl);
    nv_file_private_t *nvfp = NV_GET_FILE_PRIVATE(file);
    static int count = 0;

    nv_printf(NV_DBG_INFO, "NVRM: nvidia_ctl_open\n");

    down(&nvl->ldata_lock);

    /* save the nv away in file->private_data */
    nvfp->nvptr = nvl;

    if (NV_ATOMIC_READ(nvl->usage_count) == 0)
    {
        init_waitqueue_head(&nv_ctl_waitqueue);

        nv->flags |= (NV_FLAG_OPEN | NV_FLAG_CONTROL);

        if ((nv_acpi_init() < 0) &&
            (count++ < NV_MAX_RECURRING_WARNING_MESSAGES))
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: failed to register with the ACPI subsystem!\n");
        }
    }

    NV_ATOMIC_INC(nvl->usage_count);
    up(&nvl->ldata_lock);

    return 0;
}


/*
** nvidia_ctl_close
*/
static int
nvidia_ctl_close(
    struct inode *inode,
    struct file *file
)
{
    nv_alloc_t *at, *next;
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_FILEP(file);
    nv_state_t *nv = NV_STATE_PTR(nvl);
    nv_file_private_t *nvfp = NV_GET_FILE_PRIVATE(file);
    nv_stack_t *sp = nvfp->sp;
    static int count = 0;
    unsigned int i;

    nv_printf(NV_DBG_INFO, "NVRM: nvidia_ctl_close\n");

    down(&nvl->ldata_lock);
    if (NV_ATOMIC_DEC_AND_TEST(nvl->usage_count))
    {
        nv->flags &= ~NV_FLAG_OPEN;

        if ((nv_acpi_uninit() < 0) &&
            (count++ < NV_MAX_RECURRING_WARNING_MESSAGES))
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: failed to unregister from the ACPI subsystem!\n");
        }
    }
    up(&nvl->ldata_lock);

    rm_purge_mmap_contexts(sp, nv, file);
    rm_free_unused_clients(sp, nv, nvfp);

    if (nvfp->free_list != NULL)
    {
        at = nvfp->free_list;
        while (at != NULL)
        {
            next = at->next;
            if (at->pid == os_get_current_process())
                NV_PRINT_AT(NV_DBG_MEMINFO, at);
            nv_free_pages(nv, at->num_pages,
                          NV_ALLOC_MAPPING_CONTIG(at->flags),
                          NV_ALLOC_MAPPING(at->flags),
                          (void *)at);
            at = next;
        }
    }

    for (i = 0; i < NV_FOPS_STACK_INDEX_COUNT; ++i)
    {
        NV_KMEM_CACHE_FREE_STACK(nvfp->fops_sp[i]);
    }

    nv_free_file_private(nvfp);
    NV_SET_FILE_PRIVATE(file, NULL);

    NV_KMEM_CACHE_FREE_STACK(sp);

    return 0;
}


void   NV_API_CALL  nv_set_dma_address_size(
    nv_state_t  *nv,
    NvU32       phys_addr_bits
)
{
    nv_linux_state_t *nvl;

    nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    nvl->dev->dma_mask = (((u64)1) << phys_addr_bits) - 1;
}

#if defined(NV_VMAP_PRESENT)
static unsigned long
nv_map_guest_pages(nv_alloc_t *at,
                   NvU64 address,
                   NvU32 page_count,
                   NvU32 page_idx)
{
    struct page **pages;
    NvU32 j;
    unsigned long virt_addr;

    NV_KMALLOC(pages, sizeof(struct page *) * page_count);
    if (pages == NULL)
    {
        nv_printf(NV_DBG_ERRORS,
                  "NVRM: failed to allocate vmap() page descriptor table!\n");
        return 0;
    }

    for (j = 0; j < page_count; j++)
    {
        pages[j] = NV_GET_PAGE_STRUCT(at->page_table[page_idx+j]->phys_addr);
    }

    NV_VMAP(virt_addr, pages, page_count, NV_ALLOC_MAPPING_CACHED(at->flags));
    NV_KFREE(pages, sizeof(struct page *) * page_count);

    return virt_addr;
}
#endif

RM_STATUS NV_API_CALL
nv_alias_pages(
    nv_state_t *nv,
    NvU32 page_cnt,
    NvU32 contiguous,
    NvU32 cache_type,
    NvU64 guest_id,
    NvU64 *pte_array,
    void **priv_data
)
{
    nv_alloc_t *at;
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    NvU32 i=0;
    nv_pte_t *page_ptr = NULL;

    at = nvos_create_alloc(nvl->dev, page_cnt);

    if (at == NULL)
    {
        return RM_ERR_NO_MEMORY;
    }

    at->flags = nv_alloc_init_flags(cache_type, contiguous, 0);
    at->flags |= NV_ALLOC_TYPE_GUEST;

    at->order = nv_calc_order(at->num_pages * PAGE_SIZE);

    for (i=0; i < at->num_pages; ++i)
    {
        page_ptr = at->page_table[i];

        if (contiguous && i>0)
        {
            page_ptr->dma_addr = pte_array[0] + (i << PAGE_SHIFT);
        }
        else
        {
            page_ptr->dma_addr  = pte_array[i];
        }

        page_ptr->phys_addr = page_ptr->dma_addr;

        /* aliased pages will be mapped on demand. */
        page_ptr->virt_addr = 0x0;
    }

    at->guest_id = guest_id;
    *priv_data = at;
    NV_ATOMIC_INC(at->usage_count);

    NV_PRINT_AT(NV_DBG_MEMINFO, at);

    return RM_OK;
}

void* NV_API_CALL nv_alloc_kernel_mapping(
    nv_state_t *nv,
    void       *pAllocPrivate,
    NvU64       pageIndex,
    NvU32       pageOffset,
    NvU64       size,
    void      **pPrivate
)
{
    nv_alloc_t *at = pAllocPrivate;
#if defined(NV_VMAP_PRESENT)
    NvU32 j, page_count;
    unsigned long virt_addr;
    struct page **pages;
#endif

    if (((size + pageOffset) <= PAGE_SIZE) &&
         !NV_ALLOC_MAPPING_GUEST(at->flags) && !NV_ALLOC_MAPPING_ALIASED(at->flags))
    {
        *pPrivate = NULL;
        return (void *)(at->page_table[pageIndex]->virt_addr + pageOffset);
    }
    else
    {
#if defined(NV_VMAP_PRESENT)
        size += pageOffset;
        page_count = (size >> PAGE_SHIFT) + ((size & ~NV_PAGE_MASK) ? 1 : 0);

        if (NV_ALLOC_MAPPING_GUEST(at->flags))
        {
            virt_addr = nv_map_guest_pages(at,
                                           nv->bars[NV_GPU_BAR_INDEX_REGS].cpu_address,
                                           page_count, pageIndex);
        }
        else
        {
            NV_KMALLOC(pages, sizeof(struct page *) * page_count);
            if (pages == NULL)
            {
                nv_printf(NV_DBG_ERRORS,
                          "NVRM: failed to allocate vmap() page descriptor table!\n");
                return NULL;
            }

            for (j = 0; j < page_count; j++)
              pages[j] = NV_GET_PAGE_STRUCT(at->page_table[pageIndex+j]->phys_addr);

            NV_VMAP(virt_addr, pages, page_count, NV_ALLOC_MAPPING_CACHED(at->flags));
            NV_KFREE(pages, sizeof(struct page *) * page_count);
        }

        if (virt_addr == 0)
        {
            nv_printf(NV_DBG_ERRORS, "NVRM: failed to map pages!\n");
            return NULL;
        }

        *pPrivate = (void *)(NvUPtr)page_count;
        return (void *)(virt_addr + pageOffset);
#else
        nv_printf(NV_DBG_ERRORS,
            "NVRM: This version of the Linux kernel does not provide the vmap()\n"
            "NVRM: kernel interface.  If you see this message, please update\n"
            "NVRM: your kernel to Linux 2.4.22 or install a distribution kernel\n"
            "NVRM: that supports the vmap() kernel interface.\n");
#endif
    }

    return NULL;
}

RM_STATUS NV_API_CALL nv_free_kernel_mapping(
    nv_state_t *nv,
    void       *pAllocPrivate,
    void       *address,
    void       *pPrivate
)
{
#if defined(NV_VMAP_PRESENT)
    nv_alloc_t *at = pAllocPrivate;
    unsigned long virt_addr;
    NvU32 page_count;

    virt_addr = ((NvUPtr)address & NV_PAGE_MASK);
    page_count = (NvUPtr)pPrivate;

    if (NV_ALLOC_MAPPING_GUEST(at->flags))
    {
        NV_IOUNMAP((void *)virt_addr, (page_count * PAGE_SIZE));
    }
    else if (pPrivate != NULL)
    {
        NV_VUNMAP(virt_addr, page_count);
    }
#endif
    return RM_OK;
}

RM_STATUS NV_API_CALL nv_alloc_pages(
    nv_state_t *nv,
    NvU32       page_count,
    NvBool      contiguous,
    NvU32       cache_type,
    NvBool      zeroed,
    NvU64      *pte_array,
    void      **priv_data
)
{
    nv_alloc_t *at;
    RM_STATUS status = RM_ERR_NO_MEMORY;
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    NvU32 i, memory_type;

    nv_printf(NV_DBG_MEMINFO, "NVRM: VM: nv_alloc_pages: %d pages\n", page_count);
    nv_printf(NV_DBG_MEMINFO, "NVRM: VM:    contig %d  cache_type %d\n",
        contiguous, cache_type);

    memory_type = NV_MEMORY_TYPE_SYSTEM;

#if !defined(NV_VMWARE)
    if (nv_encode_caching(NULL, cache_type, memory_type))
        return RM_ERR_NOT_SUPPORTED;
#endif

    at = nvos_create_alloc(nvl->dev, page_count);
    if (at == NULL)
        return RM_ERR_NO_MEMORY;

    at->flags = nv_alloc_init_flags(cache_type, contiguous, zeroed);

    if (NV_ALLOC_MAPPING_CONTIG(at->flags))
        status = nv_alloc_contig_pages(nv, at);
    else
        status = nv_alloc_system_pages(nv, at);

    if (status != RM_OK)
        goto failed;

    for (i = 0; i < ((contiguous) ? 1 : page_count); i++)
        pte_array[i] = at->page_table[i]->dma_addr;

    *priv_data = at;
    NV_ATOMIC_INC(at->usage_count);

    NV_PRINT_AT(NV_DBG_MEMINFO, at);

    return RM_OK;

failed:
    nvos_free_alloc(at);

    return status;
}

RM_STATUS NV_API_CALL nv_free_pages(
    nv_state_t *nv,
    NvU32 page_count,
    NvBool contiguous,
    NvU32 cache_type,
    void *priv_data
)
{
    RM_STATUS rmStatus = RM_OK;
    nv_alloc_t *at = priv_data;

    nv_printf(NV_DBG_MEMINFO, "NVRM: VM: nv_free_pages: 0x%x\n", page_count);

    NV_PRINT_AT(NV_DBG_MEMINFO, at);

    /*
     * If the 'at' usage count doesn't drop to zero here, not all of
     * the user mappings have been torn down in time - we can't
     * safely free the memory. We report success back to the RM, but
     * defer the actual free operation until later.
     *
     * This is described in greater detail in the comments above the
     * nvidia_vma_(open|release)() callbacks in nv-mmap.c.
     */
    if (!NV_ATOMIC_DEC_AND_TEST(at->usage_count))
        return RM_OK;

    if (!NV_ALLOC_MAPPING_GUEST(at->flags))
    {
        if (NV_ALLOC_MAPPING_CONTIG(at->flags))
            nv_free_contig_pages(at);
        else
            nv_free_system_pages(at);
    }

    nvos_free_alloc(at);

    return rmStatus;
}

static void nv_lock_init_locks
(
    nv_state_t *nv
)
{
    nv_linux_state_t *nvl;
    nvl = NV_GET_NVL_FROM_NV_STATE(nv);

    NV_INIT_MUTEX(&nvl->ldata_lock);

    NV_ATOMIC_SET(nvl->usage_count, 0);
}

void NV_API_CALL nv_post_event(
    nv_state_t *nv,
    nv_event_t *event,
    NvU32       handle,
    NvU32       index,
    NvBool      data_valid
)
{
    nv_file_private_t *nvfp = event->file;
    unsigned long eflags;
    nvidia_event_t *nvet;

    NV_SPIN_LOCK_IRQSAVE(&nvfp->fp_lock, eflags);

    if (data_valid)
    {
        NV_KMALLOC_ATOMIC(nvet, sizeof(nvidia_event_t));
        if (nvet == NULL)
        {
            NV_SPIN_UNLOCK_IRQRESTORE(&nvfp->fp_lock, eflags);
            return;
        }

        if (nvfp->event_tail != NULL)
            nvfp->event_tail->next = nvet;
        if (nvfp->event_head == NULL)
            nvfp->event_head = nvet;
        nvfp->event_tail = nvet;
        nvet->next = NULL;

        nvet->event = *event;
        nvet->event.hObject = handle;
        nvet->event.index = index;
    }

    nvfp->event_pending = TRUE;
    wake_up_interruptible(&nvfp->waitqueue);

    NV_SPIN_UNLOCK_IRQRESTORE(&nvfp->fp_lock, eflags);
}

int NV_API_CALL nv_get_event(
    nv_state_t *nv,
    void       *file,
    nv_event_t *event,
    NvU32      *pending
)
{
    nv_file_private_t *nvfp = file;
    nvidia_event_t *nvet;
    unsigned long eflags;

    NV_SPIN_LOCK_IRQSAVE(&nvfp->fp_lock, eflags);

    nvet = nvfp->event_head;
    if (nvet == NULL)
    {
        NV_SPIN_UNLOCK_IRQRESTORE(&nvfp->fp_lock, eflags);
        return RM_ERROR;
    }

    *event = nvet->event;

    if (nvfp->event_tail == nvet)
        nvfp->event_tail = NULL;
    nvfp->event_head = nvet->next;

    *pending = (nvfp->event_head != NULL);

    NV_SPIN_UNLOCK_IRQRESTORE(&nvfp->fp_lock, eflags);

    NV_KFREE(nvet, sizeof(nvidia_event_t));

    return RM_OK;
}

int NV_API_CALL nv_start_rc_timer(
    nv_state_t *nv
)
{
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);

    if (nv->rc_timer_enabled)
        return -1;

    nv_printf(NV_DBG_INFO, "NVRM: initializing rc timer\n");

#if defined(NV_TIMER_SETUP_PRESENT)
    timer_setup(&nvl->rc_timer, nvidia_rc_timer_with_timer_list, 0);
#else
    init_timer(&nvl->rc_timer);
    nvl->rc_timer.function = nvidia_rc_timer_with_anon_data;
    nvl->rc_timer.data = (unsigned long) nvl;
#endif

    nv->rc_timer_enabled = 1;
    mod_timer(&nvl->rc_timer, jiffies + HZ); /* set our timeout for 1 second */
    nv_printf(NV_DBG_INFO, "NVRM: rc timer initialized\n");

    return 0;
}

int NV_API_CALL nv_stop_rc_timer(
    nv_state_t *nv
)
{
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);

    if (!nv->rc_timer_enabled)
        return -1;

    nv_printf(NV_DBG_INFO, "NVRM: stopping rc timer\n");
    nv->rc_timer_enabled = 0;
    nv_timer_delete_sync(&nvl->rc_timer);
    nv_printf(NV_DBG_INFO, "NVRM: rc timer stopped\n");

    return 0;
}

static void
nvos_validate_assigned_gpus(struct pci_dev *dev)
{
    NvU32 i;

    if (NV_IS_ASSIGN_GPU_PCI_INFO_SPECIFIED())
    {
        for (i = 0; i < nv_assign_gpu_count; i++)
        {
            if ((nv_assign_gpu_pci_info[i].domain == NV_PCI_DOMAIN_NUMBER(dev)) &&
                (nv_assign_gpu_pci_info[i].bus == NV_PCI_BUS_NUMBER(dev)) &&
                (nv_assign_gpu_pci_info[i].slot == NV_PCI_SLOT_NUMBER(dev)))
            {
                nv_assign_gpu_pci_info[i].valid = NV_TRUE;
                return;
            }
        }
    }
}

/* make sure the pci_driver called probe for all of our devices.
 * we've seen cases where rivafb claims the device first and our driver
 * doesn't get called.
 */
static int
nvos_count_devices(nv_stack_t *sp)
{
    struct pci_dev *dev;
    int count = 0;

    dev = NV_PCI_GET_CLASS(PCI_CLASS_DISPLAY_VGA << 8, NULL);
    while (dev)
    {
        if ((dev->vendor == 0x10de) && (dev->device >= 0x20) &&
            !rm_is_legacy_device(sp, dev->device, TRUE))
        {
            count++;
            nvos_validate_assigned_gpus(dev);
        }
        dev = NV_PCI_GET_CLASS(PCI_CLASS_DISPLAY_VGA << 8, dev);
    }

    dev = NV_PCI_GET_CLASS(PCI_CLASS_DISPLAY_3D << 8, NULL);
    while (dev)
    {
        if ((dev->vendor == 0x10de) && (dev->device >= 0x20) &&
            !rm_is_legacy_device(sp, dev->device, TRUE))
        {
            count++;
            nvos_validate_assigned_gpus(dev);
        }
        dev = NV_PCI_GET_CLASS(PCI_CLASS_DISPLAY_3D << 8, dev);
    }

    dev = NV_PCI_GET_CLASS(PCI_CLASS_MULTIMEDIA_OTHER << 8, NULL);
    while (dev)
    {
        if ((dev->vendor == 0x10de) && (dev->device == 0x0e00))
            count++;
        dev = NV_PCI_GET_CLASS(PCI_CLASS_MULTIMEDIA_OTHER << 8, dev);
    }

    if (NV_IS_ASSIGN_GPU_PCI_INFO_SPECIFIED())
    {
        NvU32 i;

        for (i = 0; i < nv_assign_gpu_count; i++)
        {
            if (nv_assign_gpu_pci_info[i].valid == NV_TRUE)
                count++;
        }
    }

    return count;
}

/* find nvidia devices and set initial state */
static int
nvidia_probe
(
    struct pci_dev *dev,
    const struct pci_device_id *id_table
)
{
    nv_state_t *nv;
    nv_linux_state_t *nvl = NULL;
    unsigned int i, j;
    int flags = 0;
    nv_stack_t *sp = NULL;

    if (NV_IS_SMU_DEVICE(dev))
    {
        return nvidia_smu_probe(dev);
    }

    nv_printf(NV_DBG_SETUP, "NVRM: probing 0x%x 0x%x, class 0x%x\n",
        dev->vendor, dev->device, dev->class);

    if ((dev->class == (PCI_CLASS_MULTIMEDIA_OTHER << 8)) &&
        (dev->device == 0x0e00))
    {
        flags = NV_FLAG_GVI;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return -1;
    }

    if (!(flags & NV_FLAG_GVI))
    {
        if ((dev->vendor != 0x10de) || (dev->device < 0x20) ||
            ((dev->class != (PCI_CLASS_DISPLAY_VGA << 8)) &&
             (dev->class != (PCI_CLASS_DISPLAY_3D << 8))) ||
            rm_is_legacy_device(sp, dev->device, FALSE))
        {
            nv_printf(NV_DBG_ERRORS, "NVRM: ignoring the legacy GPU %04x:%02x:%02x.%x\n",
                      NV_PCI_DOMAIN_NUMBER(dev), NV_PCI_BUS_NUMBER(dev), NV_PCI_SLOT_NUMBER(dev),
                      PCI_FUNC(dev->devfn));
            goto failed;
        }
    }

    if (NV_IS_ASSIGN_GPU_PCI_INFO_SPECIFIED())
    {
        for (i = 0; i < nv_assign_gpu_count; i++)
        {
            if (((nv_assign_gpu_pci_info[i].domain == NV_PCI_DOMAIN_NUMBER(dev)) &&
                 (nv_assign_gpu_pci_info[i].bus == NV_PCI_BUS_NUMBER(dev)) &&
                 (nv_assign_gpu_pci_info[i].slot == NV_PCI_SLOT_NUMBER(dev))) &&
                (nv_assign_gpu_pci_info[i].valid))
                break;
        }

        if (i == nv_assign_gpu_count)
        {
            goto failed;
        }
    }

    num_probed_nv_devices++;

    if (pci_enable_device(dev) != 0)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: pci_enable_device failed, aborting\n");
        goto failed;
    }

    if (dev->irq == 0)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: Can't find an IRQ for your NVIDIA card!\n");
        nv_printf(NV_DBG_ERRORS, "NVRM: Please check your BIOS settings.\n");
        nv_printf(NV_DBG_ERRORS, "NVRM: [Plug & Play OS] should be set to NO\n");
        nv_printf(NV_DBG_ERRORS, "NVRM: [Assign IRQ to VGA] should be set to YES \n");
        goto failed;
    }

    for (i = 0; i < (NV_GPU_NUM_BARS - 1); i++)
    {
        if (NV_PCI_RESOURCE_VALID(dev, i))
        {
#if defined(NV_PCI_MAX_MMIO_BITS_SUPPORTED)
            if ((NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_MEM_TYPE_64) &&
                ((NV_PCI_RESOURCE_START(dev, i) >> NV_PCI_MAX_MMIO_BITS_SUPPORTED)))
            {
                nv_printf(NV_DBG_ERRORS,
                    "NVRM: This is a 64-bit BAR mapped above %dGB by the system\n"
                    "NVRM: BIOS or the %s kernel. This PCI I/O region assigned\n"
                    "NVRM: to your NVIDIA device is not supported by the kernel.\n"
                    "NVRM: BAR%d is %dM @ 0x%llx (PCI:%04x:%02x:%02x.%x)\n",
                    (1 << (NV_PCI_MAX_MMIO_BITS_SUPPORTED - 30)),
                    NV_KERNEL_NAME, i,
                    (NV_PCI_RESOURCE_SIZE(dev, i) >> 20),
                    (NvU64)NV_PCI_RESOURCE_START(dev, i),
                    NV_PCI_DOMAIN_NUMBER(dev),
                    NV_PCI_BUS_NUMBER(dev), NV_PCI_SLOT_NUMBER(dev),
                    PCI_FUNC(dev->devfn));
                goto failed;
            }
#endif
#if !defined(NV_VMWARE)
            if ((NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_MEM_TYPE_64) &&
                (NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_MEM_PREFETCH))
            {
                struct pci_dev *bridge = dev->bus->self;
                NvU32 base_upper, limit_upper;

                if (bridge == NULL)
                    continue;

                pci_read_config_dword(dev, NVRM_PCICFG_BAR_OFFSET(i) + 4,
                        &base_upper);
                if (base_upper == 0)
                    continue;

                pci_read_config_dword(bridge, PCI_PREF_BASE_UPPER32,
                        &base_upper);
                pci_read_config_dword(bridge, PCI_PREF_LIMIT_UPPER32,
                        &limit_upper);

                if ((base_upper != 0) && (limit_upper != 0))
                    continue;

                nv_printf(NV_DBG_ERRORS,
                    "NVRM: This is a 64-bit BAR mapped above 4GB by the system\n"
                    "NVRM: BIOS or the %s kernel, but the PCI bridge\n"
                    "NVRM: immediately upstream of this GPU does not define\n"
                    "NVRM: a matching prefetchable memory window.\n",
                    NV_KERNEL_NAME);
                nv_printf(NV_DBG_ERRORS,
                    "NVRM: This may be due to a known Linux kernel bug.  Please\n"
                    "NVRM: see the README section on 64-bit BARs for additional\n"
                    "NVRM: information.\n");
                goto failed;
            }
#endif
                continue;
        }
        nv_printf(NV_DBG_ERRORS,
            "NVRM: This PCI I/O region assigned to your NVIDIA device is invalid:\n"
            "NVRM: BAR%d is %dM @ 0x%llx (PCI:%04x:%02x:%02x.%x)\n", i,
            (NV_PCI_RESOURCE_SIZE(dev, i) >> 20),
            (NvU64)NV_PCI_RESOURCE_START(dev, i),
            NV_PCI_DOMAIN_NUMBER(dev),
            NV_PCI_BUS_NUMBER(dev), NV_PCI_SLOT_NUMBER(dev), PCI_FUNC(dev->devfn));
#if defined(NVCPU_X86)
        if ((NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_MEM_TYPE_64) &&
            ((NV_PCI_RESOURCE_START(dev, i) >> PAGE_SHIFT) > 0xfffffULL))
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: This is a 64-bit BAR mapped above 4GB by the system\n"
                "NVRM: BIOS or the Linux kernel.  The NVIDIA Linux/x86\n"
                "NVRM: graphics driver and other system software components\n"
                "NVRM: do not support this configuration.\n");
        }
        else
#endif
        if (NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_MEM_TYPE_64)
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: This is a 64-bit BAR, which some operating system\n"
                "NVRM: kernels and other system software components are known\n"
                "NVRM: to handle incorrectly.  Please see the README section\n"
                "NVRM: on 64-bit BARs for more information.\n");
        }
        else
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: The system BIOS may have misconfigured your GPU.\n");
        }
        goto failed;
    }

    if (!request_mem_region(NV_PCI_RESOURCE_START(dev, NV_GPU_BAR_INDEX_REGS),
                            NV_PCI_RESOURCE_SIZE(dev, NV_GPU_BAR_INDEX_REGS), NV_DEV_NAME))
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: request_mem_region failed for %dM @ 0x%llx. This can\n"
            "NVRM: occur when a driver such as rivatv is loaded and claims\n"
            "NVRM: ownership of the device's registers.\n",
            (NV_PCI_RESOURCE_SIZE(dev, NV_GPU_BAR_INDEX_REGS) >> 20),
            (NvU64)NV_PCI_RESOURCE_START(dev, NV_GPU_BAR_INDEX_REGS));
        goto failed;
    }

    NV_KMALLOC(nvl, sizeof(nv_linux_state_t));
    if (nvl == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate memory\n");
        goto err_not_supported;
    }

    os_mem_set(nvl, 0, sizeof(nv_linux_state_t));

    nv  = NV_STATE_PTR(nvl);

    pci_set_drvdata(dev, (void *)nvl);

    /* default to 32-bit PCI bus address space */
    dev->dma_mask = 0xffffffffULL;

    nvl->dev               = dev;
    nv->pci_info.vendor_id = dev->vendor;
    nv->pci_info.device_id = dev->device;
    nv->subsystem_id       = dev->subsystem_device;
    nv->os_state           = (void *) nvl;
    nv->pci_info.domain    = NV_PCI_DOMAIN_NUMBER(dev);
    nv->pci_info.bus       = NV_PCI_BUS_NUMBER(dev);
    nv->pci_info.slot      = NV_PCI_SLOT_NUMBER(dev);
    nv->handle             = dev;
    nv->flags             |= flags;

    if (NVOS_IS_VMWARE)
    {
        nvl->minor_num     = num_nv_devices;
    }

    nv_lock_init_locks(nv);

    for (i = 0, j = 0; i < NVRM_PCICFG_NUM_BARS && j < NV_GPU_NUM_BARS; i++)
    {
        if ((NV_PCI_RESOURCE_VALID(dev, i)) &&
            (NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_SPACE)
                == PCI_BASE_ADDRESS_SPACE_MEMORY)
        {
            NvU32 bar = 0;
            nv->bars[j].offset = NVRM_PCICFG_BAR_OFFSET(i);
            pci_read_config_dword(dev, nv->bars[j].offset, &bar);
            nv->bars[j].bus_address = (bar & PCI_BASE_ADDRESS_MEM_MASK);
            if (NV_PCI_RESOURCE_FLAGS(dev, i) & PCI_BASE_ADDRESS_MEM_TYPE_64)
            {
                pci_read_config_dword(dev, nv->bars[j].offset + 4, &bar);
                nv->bars[j].bus_address |= (((NvU64)bar) << 32);
            }
            nv->bars[j].cpu_address = NV_PCI_RESOURCE_START(dev, i);
            nv->bars[j].strapped_size = NV_PCI_RESOURCE_SIZE(dev, i);
            nv->bars[j].size = nv->bars[j].strapped_size;
            j++;
        }
    }
    nv->regs = &nv->bars[NV_GPU_BAR_INDEX_REGS];
    nv->fb   = &nv->bars[NV_GPU_BAR_INDEX_FB];

    nv->interrupt_line = dev->irq;

    pci_set_master(dev);

#if defined(CONFIG_VGA_ARB)
#if defined(VGA_DEFAULT_DEVICE)
#if defined(NV_VGA_TRYGET_PRESENT)
    vga_tryget(VGA_DEFAULT_DEVICE, VGA_RSRC_LEGACY_MASK);
#endif
#endif
    vga_set_legacy_decoding(dev, VGA_RSRC_NONE);
#endif

    if (rm_get_cpu_type(sp, &nv_cpu_type) != RM_OK)
        nv_printf(NV_DBG_ERRORS, "NVRM: error retrieving cpu type\n");
 
    if (NV_IS_GVI_DEVICE(nv))
    {
        if (!rm_gvi_init_private_state(sp, nv))
        {
            nv_printf(NV_DBG_ERRORS, "NVGVI: rm_init_gvi_private_state() failed!\n");
            goto err_not_supported;
        }

        if (rm_gvi_attach_device(sp, nv) != RM_OK)
        {
            rm_gvi_free_private_state(sp, nv);
            goto err_not_supported;
        }
    }
    else
    {
        NvU32 pmc_boot_0, pmc_boot_42;
        RM_STATUS status;

        NV_CHECK_PCI_CONFIG_SPACE(sp, nv, FALSE, TRUE, NV_MAY_SLEEP());

        if ((status = rm_is_supported_device(sp, nv, &pmc_boot_0, &pmc_boot_42)) != RM_OK)
        {
            if ((status != RM_ERR_NOT_SUPPORTED) ||
                !rm_is_legacy_arch(pmc_boot_0, pmc_boot_42))
            {
                nv_printf(NV_DBG_ERRORS,
                    "NVRM: The NVIDIA GPU %04x:%02x:%02x.%x (PCI ID: %04x:%04x)\n"
                    "NVRM: installed in this system is not supported by the %s\n"
                    "NVRM: NVIDIA %s driver release.  Please see 'Appendix\n"
                    "NVRM: A - Supported NVIDIA GPU Products' in this release's\n"
                    "NVRM: README, available on the %s driver download page\n"
                    "NVRM: at www.nvidia.com.\n",
                    nv->pci_info.domain, nv->pci_info.bus, nv->pci_info.slot,
                    PCI_FUNC(dev->devfn), nv->pci_info.vendor_id,
                    nv->pci_info.device_id, NV_VERSION_STRING, NV_KERNEL_NAME,
                    NV_KERNEL_NAME);
            }
            goto err_not_supported;
        }

        if (!rm_init_private_state(sp, nv))
        {
            nv_printf(NV_DBG_ERRORS, "NVRM: rm_init_private_state() failed!\n");
            goto err_zero_dev;
        }
    }

    nv_printf(NV_DBG_INFO,
              "NVRM: PCI:%04x:%02x:%02x.%x (%04x:%04x): BAR0 @ 0x%llx (%lluMB)\n",
              nv->pci_info.domain, nv->pci_info.bus, nv->pci_info.slot,
              PCI_FUNC(dev->devfn), nv->pci_info.vendor_id, nv->pci_info.device_id,
              nv->regs->cpu_address, (nv->regs->size >> 20));
    nv_printf(NV_DBG_INFO,
              "NVRM: PCI:%04x:%02x:%02x.%x (%04x:%04x): BAR1 @ 0x%llx (%lluMB)\n",
              nv->pci_info.domain, nv->pci_info.bus, nv->pci_info.slot,
              PCI_FUNC(dev->devfn), nv->pci_info.vendor_id, nv->pci_info.device_id,
              nv->fb->cpu_address, (nv->fb->size >> 20));

    num_nv_devices++;

    for (i = 0; i < NV_GPU_NUM_BARS; i++)
    {
        if (nv->bars[i].size != 0)
        {
            if (nv_user_map_register(nv->bars[i].cpu_address,
                nv->bars[i].strapped_size) != 0)
            {
                nv_printf(NV_DBG_ERRORS,
                          "NVRM: failed to register usermap for BAR %u!\n", i);
                for (j = 0; j < i; j++)
                {
                    nv_user_map_unregister(nv->bars[j].cpu_address,
                                           nv->bars[j].strapped_size);
                }
                goto err_zero_dev;
            }
        }
    }

    /*
     * The newly created nvl object is added to the nv_linux_devices global list
     * only after all the initialization operations for that nvl object are
     * completed, so as to protect against simultaneous lookup operations which
     * may discover a partially initialized nvl object in the list
     */
    LOCK_NV_LINUX_DEVICES();
    if (nv_linux_devices == NULL)
        nv_linux_devices = nvl;
    else
    {
        nv_linux_state_t *tnvl;
        for (tnvl = nv_linux_devices; tnvl->next != NULL;  tnvl = tnvl->next);
        tnvl->next = nvl;
    }
    UNLOCK_NV_LINUX_DEVICES();
#if !defined(NV_VMWARE)
    if (nvidia_frontend_add_device((void *)&nv_fops, nvl) != 0) 
        goto err_zero_dev;
#endif
    nv_procfs_add_gpu(nvl);

    NV_KMEM_CACHE_FREE_STACK(sp);

    return 0;

err_zero_dev:
    rm_free_private_state(sp, nv);
err_not_supported:
    if (nvl != NULL)
    {
        NV_KFREE(nvl, sizeof(nv_linux_state_t));
    }
    release_mem_region(NV_PCI_RESOURCE_START(dev, NV_GPU_BAR_INDEX_REGS),
                       NV_PCI_RESOURCE_SIZE(dev, NV_GPU_BAR_INDEX_REGS));
    NV_PCI_DISABLE_DEVICE(dev);
    pci_set_drvdata(dev, NULL);
failed:
    NV_KMEM_CACHE_FREE_STACK(sp);
    return -1;
}

void nvidia_remove(struct pci_dev *dev)
{
    nv_linux_state_t *nvl = NULL;
    nv_state_t *nv;
    nv_stack_t *sp = NULL;
    NvU32 i;

    nv_printf(NV_DBG_SETUP, "NVRM: removing GPU %04x:%02x:%02x.%x\n",
              NV_PCI_DOMAIN_NUMBER(dev), NV_PCI_BUS_NUMBER(dev),
              NV_PCI_SLOT_NUMBER(dev), PCI_FUNC(dev->devfn));

    if (NV_IS_SMU_DEVICE(dev))
    {
        return;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: %s failed to allocate stack!\n", __FUNCTION__);
        return;
    }

    LOCK_NV_LINUX_DEVICES();
    nvl = pci_get_drvdata(dev);
    if (!nvl || (nvl->dev != dev))
    {
        goto done;
    }

    nv = NV_STATE_PTR(nvl);
    if (nvl == nv_linux_devices)
        nv_linux_devices = nvl->next;
    else
    {
        nv_linux_state_t *tnvl;
        for (tnvl = nv_linux_devices; tnvl->next != nvl;  tnvl = tnvl->next);
        tnvl->next = nvl->next;
    }

    /* Remove proc entry for this GPU */
    nv_procfs_remove_gpu(nvl);

    down(&nvl->ldata_lock);
    UNLOCK_NV_LINUX_DEVICES();

#if !defined(NV_VMWARE)
    /* Update the frontend data structures */
    nvidia_frontend_remove_device((void *)&nv_fops, nvl);
#endif

#if defined(NV_UVM_ENABLE) || defined(NV_UVM_NEXT_ENABLE)
    if (!NV_IS_GVI_DEVICE(nv))
    {
        NvU8 *uuid;
        // Inform UVM before disabling adapter
        if(rm_get_gpu_uuid_raw(sp, nv, &uuid, NULL) == RM_OK)
        {
            // this function cannot fail
            nv_uvm_notify_stop_device(uuid);
            // get_uuid allocates memory for this call free it here
            os_free_mem(uuid);
        }
    }
#endif

    if ((nv->flags & NV_FLAG_PERSISTENT_SW_STATE) || (nv->flags & NV_FLAG_OPEN))
    {
        if (nv->flags & NV_FLAG_PERSISTENT_SW_STATE)
        {
            rm_disable_gpu_state_persistence(sp, nv);
        }
        NV_SHUTDOWN_ADAPTER(sp, nv, nvl);
        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);
        NV_KMEM_CACHE_FREE_STACK(nvl->isr_bh_sp);
        NV_KMEM_CACHE_FREE_STACK(nvl->pci_cfgchk_sp);
        NV_KMEM_CACHE_FREE_STACK(nvl->isr_sp);
    }

    num_probed_nv_devices--;

    pci_set_drvdata(dev, NULL);

    if (NV_IS_GVI_DEVICE(nv))
    {
        NV_TASKQUEUE_FLUSH();
        rm_gvi_detach_device(sp, nv);
        rm_gvi_free_private_state(sp, nv);
    }
    else
    {
        for (i = 0; i < NV_GPU_NUM_BARS; i++)
        {
            if (nv->bars[i].size != 0)
            {
                nv_user_map_unregister(nv->bars[i].cpu_address,
                                       nv->bars[i].strapped_size);
            }
        }
        rm_i2c_remove_adapters(sp, nv);
        rm_free_private_state(sp, nv);
    }
    release_mem_region(NV_PCI_RESOURCE_START(dev, NV_GPU_BAR_INDEX_REGS),
                       NV_PCI_RESOURCE_SIZE(dev, NV_GPU_BAR_INDEX_REGS));
    NV_PCI_DISABLE_DEVICE(dev);
    num_nv_devices--;

    NV_KFREE(nvl, sizeof(nv_linux_state_t));
    NV_KMEM_CACHE_FREE_STACK(sp);
    return;

done:
    UNLOCK_NV_LINUX_DEVICES();
    NV_KMEM_CACHE_FREE_STACK(sp);
}

static int
nvidia_smu_probe
(
    struct pci_dev *dev
)
{
    nv_smu_state_t *nv = &nv_smu_device;

    nv_printf(NV_DBG_SETUP, "NVRM: probing 0x%x 0x%x, class 0x%x\n",
        dev->vendor, dev->device, dev->class);

    if ((dev->vendor != 0x10de) ||
        (dev->class != (PCI_CLASS_PROCESSOR_CO << 8)) ||
        (dev->device != NV_PCI_DEVICE_ID_SMU))
    {
        nv_printf(NV_DBG_INFO, "NVRM: ignoring the SMU %04x:%02x:%02x.%x\n",
                  NV_PCI_DOMAIN_NUMBER(dev), NV_PCI_BUS_NUMBER(dev),
                  NV_PCI_SLOT_NUMBER(dev), PCI_FUNC(dev->devfn));
        goto failed;
    }

    if (nv->handle != NULL)
    {
        nv_printf(NV_DBG_INFO,
            "NVRM: More than one SMU device? Driver not yet designed to handle this case\n");
        goto failed;
    }

    if (pci_enable_device(dev) != 0)
    {
        nv_printf(NV_DBG_INFO,
            "NVRM: pci_enable_device for SMU device failed, aborting\n");
        goto failed;
    }

    // validate BAR0
    if (!NV_PCI_RESOURCE_VALID(dev, 0))
    {
        nv_printf(NV_DBG_INFO,
            "NVRM: This PCI I/O region assigned to the SMU device is invalid:\n"
            "NVRM: BAR0 is %dM @ 0x%08x (PCI:%04x:%02x:%02x.%x)\n",
            NV_PCI_RESOURCE_SIZE(dev, 0) >> 20, NV_PCI_RESOURCE_START(dev, 0),
            NV_PCI_DOMAIN_NUMBER(dev), NV_PCI_BUS_NUMBER(dev),
            NV_PCI_SLOT_NUMBER(dev), PCI_FUNC(dev->devfn));
        goto failed;
    }

    if (!request_mem_region(NV_PCI_RESOURCE_START(dev, 0),
                            NV_PCI_RESOURCE_SIZE(dev, 0), NV_DEV_NAME))
    {
        nv_printf(NV_DBG_INFO,
            "NVRM: request_mem_region failed for %dM @ 0x%08x.\n",
            NV_PCI_RESOURCE_SIZE(dev, 0) >> 20,
            NV_PCI_RESOURCE_START(dev, 0));

        goto failed;
    }

    pci_set_drvdata(dev, (void *)nv);

    /* default to 32-bit PCI bus address space */
    dev->dma_mask = 0xffffffffULL;

    nv->pci_info.vendor_id     = dev->vendor;
    nv->pci_info.device_id     = dev->device;
    nv->pci_info.domain        = NV_PCI_DOMAIN_NUMBER(dev);
    nv->pci_info.bus           = NV_PCI_BUS_NUMBER(dev);
    nv->pci_info.slot          = NV_PCI_SLOT_NUMBER(dev);
    nv->handle                 = dev;

    if ((NV_PCI_RESOURCE_VALID(dev, 0)) &&
        (NV_PCI_RESOURCE_FLAGS(dev, 0) & PCI_BASE_ADDRESS_SPACE) == PCI_BASE_ADDRESS_SPACE_MEMORY)
    {
        nv->bar0.cpu_address = NV_PCI_RESOURCE_START(dev, 0);
        nv->bar0.size        = NV_PCI_RESOURCE_SIZE(dev, 0);
        nv->bar0.offset      = NVRM_PCICFG_BAR_OFFSET(0);
    }

    nv->regs = &nv->bar0;

    nv_printf(NV_DBG_INFO, "NVRM: %04x:%02x:%02x.%x %04x:%04x - 0x%08x [size=%dK]\n",
              nv->pci_info.domain, nv->pci_info.bus, nv->pci_info.slot,
              PCI_FUNC(dev->devfn), nv->pci_info.vendor_id, nv->pci_info.device_id,
              nv->regs->cpu_address, nv->regs->size / (1024));

    return 0;

failed:
    return -1;
}

int NV_API_CALL nv_no_incoherent_mappings(void)
{
    return (nv_update_memory_types);
}

#if defined(NV_PM_SUPPORT_DEVICE_DRIVER_MODEL)

static int
nv_power_management(
    struct pci_dev *dev,
    u32 pci_state,
    u32 power_state
)
{
    nv_state_t *nv;
    nv_linux_state_t *lnv = NULL;
    int status = RM_OK;
    nv_stack_t *sp = NULL;

    nv_printf(NV_DBG_INFO, "NVRM: nv_power_management: %d\n", pci_state);
    lnv = pci_get_drvdata(dev);

    if (!lnv || (lnv->dev != dev))
    {
        nv_printf(NV_DBG_WARNINGS, "NVRM: PM: invalid device!\n");
        return -1;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return -1;
    }

    nv = NV_STATE_PTR(lnv);
    NV_CHECK_PCI_CONFIG_SPACE(sp, nv, TRUE, TRUE, NV_MAY_SLEEP());

    switch (pci_state)
    {
         case PCI_D3hot:
            nv_printf(NV_DBG_INFO, "NVRM: ACPI: received suspend event\n");
            status = rm_power_management(sp, nv, 0, power_state);
            tasklet_kill(&lnv->tasklet);
            nv_disable_pat_support();
            nv_pci_save_state(dev);
            break;

        case PCI_D0:
            nv_printf(NV_DBG_INFO, "NVRM: ACPI: received resume event\n");
            nv_pci_restore_state(dev);
            nv_enable_pat_support();
            tasklet_init(&lnv->tasklet, nvidia_isr_bh, (NvUPtr)NV_STATE_PTR(lnv));
            status = rm_power_management(sp, nv, 0, power_state);
            break;

        default:
            nv_printf(NV_DBG_WARNINGS, "NVRM: PM: unsupported event: %d\n", pci_state);
            status = -1;
    }

    NV_KMEM_CACHE_FREE_STACK(sp);

    if (status != RM_OK)
        nv_printf(NV_DBG_ERRORS, "NVRM: PM: failed event: %d\n", pci_state);

    return status;
}

static int
nvidia_suspend(
    struct pci_dev *dev,
    pm_message_t state
)
{
    int pci_state = -1;
    u32 power_state;
    nv_state_t *nv;
    nv_linux_state_t *lnv = NULL;

    if (NV_IS_SMU_DEVICE(dev))
    {
        return nvidia_smu_suspend();
    }

    lnv = pci_get_drvdata(dev);

    if (!lnv || (lnv->dev != dev))
    {
        nv_printf(NV_DBG_WARNINGS, "NVRM: PM: invalid device!\n");
        return -1;
    }

    nv = NV_STATE_PTR(lnv);

    if (NV_IS_GVI_DEVICE(nv))
    {
        return nv_gvi_kern_suspend(dev, state);
    }

#if !defined(NV_PM_MESSAGE_T_PRESENT)
    pci_state = state;
#elif defined(NV_PCI_CHOOSE_STATE_PRESENT)
    pci_state = PCI_D3hot;
#endif

    power_state = NV_PM_ACPI_STANDBY;

#if defined(NV_PM_MESSAGE_T_HAS_EVENT)
    if (state.event == PM_EVENT_FREEZE) /* for hibernate */
        power_state = NV_PM_ACPI_HIBERNATE;
#endif

    return nv_power_management(dev, pci_state, power_state);
}

static int
nvidia_smu_suspend(void)
{
    nv_stack_t *sp = NULL;

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return RM_ERR_NO_MEMORY;
    }

    rm_suspend_smu(sp);

    NV_KMEM_CACHE_FREE_STACK(sp);

    return 0;
}

static int
nvidia_resume(
    struct pci_dev *dev
)
{
    nv_state_t *nv;
    nv_linux_state_t *lnv = NULL;

    if (NV_IS_SMU_DEVICE(dev))
    {
        return nvidia_smu_resume();
    }

    lnv = pci_get_drvdata(dev);

    if (!lnv || (lnv->dev != dev))
    {
        nv_printf(NV_DBG_WARNINGS, "NVRM: PM: invalid device!\n");
        return -1;
    }

    nv = NV_STATE_PTR(lnv);

    if (NV_IS_GVI_DEVICE(nv))
    {
        return nv_gvi_kern_resume(dev);
    }

    return nv_power_management(dev, PCI_D0, NV_PM_ACPI_RESUME);
}

static int
nvidia_smu_resume(void)
{
    nv_stack_t *sp = NULL;

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
        return RM_ERR_NO_MEMORY;
    }

    rm_resume_smu(sp);

    NV_KMEM_CACHE_FREE_STACK(sp);

    return 0;
}

#endif /* defined(NV_PM_SUPPORT_DEVICE_DRIVER_MODEL) */

#if defined(NV_PCI_ERROR_RECOVERY)
static pci_ers_result_t
nvidia_pci_error_detected(
    struct pci_dev *dev,
    enum pci_channel_state error
)
{
    nv_linux_state_t *nvl = NULL;

    nvl = pci_get_drvdata(dev);

    if ((nvl == NULL) || (nvl->dev != dev))
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: %s: invalid device!\n", __FUNCTION__);
        return PCI_ERS_RESULT_NONE;
    }

    /*
     * TODO: See bug 1516040
     *
     * Collect driver state. Both MMIO and DMA (bus master) are disabled
     * during this callback, so we can't interact with GPU yet.
     */

    /*
     * Tell Linux to continue recovery of the device. The kernel will enable
     * MMIO for the GPU and call the mmio_enabled callback.
     */
    return PCI_ERS_RESULT_CAN_RECOVER;
}

static void
nv_print_buffer(
    NvU8    *buf,
    NvU32    size
)
{
    NvU32      size_count;
    NvU8       byte_count;
    const NvU8 bytes_per_line = 16;

    for (size_count = 0; size_count < size; size_count += bytes_per_line)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM:   ");
        for (byte_count = 0;
             (byte_count < bytes_per_line) && (size_count + byte_count < size);
             byte_count++)
        {
            if (byte_count > 0 && ((byte_count % 4) == 0))
                nv_printf(NV_DBG_ERRORS, " ");

            nv_printf(NV_DBG_ERRORS, "%02X", buf[size_count + byte_count]);
        }

        nv_printf(NV_DBG_ERRORS, "\n");
    }
}

static pci_ers_result_t
nvidia_pci_mmio_enabled(
    struct pci_dev *dev
)
{
    RM_STATUS         status = RM_OK;
    nv_stack_t       *sp = NULL;
    nv_linux_state_t *nvl = NULL;
    nv_state_t       *nv = NULL;
    NvU32             size = NV_PCI_ERS_BUFFER_SIZE;
    void             *buf = NULL;

    nvl = pci_get_drvdata(dev);

    if ((nvl == NULL) || (nvl->dev != dev))
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: %s: invalid device!\n", __FUNCTION__);
        goto done;
    }

    /* allocate memory to hold debug data for logging */
    if (os_alloc_mem(&buf, size) != RM_OK)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: %s: failed to allocate PCI ERS buffer!\n", __FUNCTION__);
        goto done;
    }

    NV_KMEM_CACHE_ALLOC_STACK(sp);
    if (sp == NULL)
    {
        nv_printf(NV_DBG_ERRORS, "NVRM: %s: failed to allocate stack!\n",
            __FUNCTION__);
        goto done;
    }

    /* collect the debug data to be logged */
    nv = NV_STATE_PTR(nvl);
    status = rm_get_gpu_debug_data(sp, nv, buf, &size);
    if (status != RM_OK)
    {
        nv_printf(NV_DBG_ERRORS,
            "NVRM: %s: failed to gather PCI ERS data! (0x%x)\n",
            __FUNCTION__, status);
        goto done;
    }

    /* dump the encoded debug data to syslog */
    nv_printf(NV_DBG_ERRORS,
        "NVRM: %s: PCI Error data (size %u bytes):\n", __FUNCTION__, size);
    nv_print_buffer((NvU8 *)buf, size);

done:
    if (buf != NULL)
    {
        if (sp != NULL)
        {
            NV_KMEM_CACHE_FREE_STACK(sp);
        }

        os_free_mem(buf);
    }

    /*
     * Tell Linux to abandon recovery of the device. The kernel might be able
     * to recover the device, but RM and clients don't yet support that.
     */
    return PCI_ERS_RESULT_DISCONNECT;
}
#endif

void* NV_API_CALL nv_get_adapter_state(
    NvU32 domain,
    NvU8  bus,
    NvU8  slot
)
{
    nv_linux_state_t *nvl;

    LOCK_NV_LINUX_DEVICES();
    for (nvl = nv_linux_devices; nvl != NULL;  nvl = nvl->next)
    {
        nv_state_t *nv = NV_STATE_PTR(nvl);
        if (nv->pci_info.domain == domain && nv->pci_info.bus == bus
            && nv->pci_info.slot == slot)
        {
            UNLOCK_NV_LINUX_DEVICES();
            return (void *) nv;
        }
    }
    UNLOCK_NV_LINUX_DEVICES();

    if (NV_PCI_MATCH_CTL_DEVICE(domain, bus, slot))
    {
        nv_state_t *nv = NV_STATE_PTR(&nv_ctl_device);
        return (void *) nv;
    }

    return NULL;
}

void* NV_API_CALL nv_get_smu_state(void)
{
    nv_smu_state_t *nv_smu = &nv_smu_device;

    if (nv_smu->handle == NULL)
    {
        return NULL;
    }

    return nv_smu;
}

RM_STATUS NV_API_CALL nv_log_error(
    nv_state_t *nv,
    NvU32       error_number,
    const char *format,
    va_list    ap
)
{
    RM_STATUS status = RM_OK;
#if defined(CONFIG_CRAY_XT)
    nv_linux_state_t *nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    if (ap != NULL)
    {
        status = nvos_forward_error_to_cray(nvl->dev, error_number,
                format, ap);
    }
#endif
    return status;
}

NvU64 NV_API_CALL nv_get_dma_start_address(
    nv_state_t *nv
)
{
    NvU64 start = 0;
#if defined(NVCPU_PPC64LE)
    struct pci_controller *host;
    nv_linux_state_t      *nvl;
    struct pci_dev        *dev;
    dma_addr_t             dma_addr;
    NvU64                  saved_dma_mask;

    nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    dev = nvl->dev;

    /*
     * IBM's Power platform, by default, only allows adapters to reserve a
     * maximum of 2GB of DMA address space. To request more, they provide
     * an "IODA2" mechanism to signal that the adapter will need more than
     * this.
     *
     * We first need to check if the platform supports this mechanism, and,
     * if it does, perform a trial DMA mapping to derive the DMA base address.
     */
    if (!machine_is(powernv))
    {
        goto done;
    }

    host = pci_bus_to_host(dev->bus);
    if ((host == NULL) || (host->dn == NULL))
    {
        goto done;
    }

    if (!of_device_is_compatible(host->dn, "ibm,ioda2-phb"))
    {
        goto done;
    }

    saved_dma_mask = dev->dma_mask;
    if (pci_set_dma_mask(dev, DMA_BIT_MASK(64)) != 0)
    {
        goto done;
    }

    dma_addr = dma_map_single(&dev->dev, NULL, 1, DMA_BIDIRECTIONAL);
    if (dma_mapping_error(&dev->dev, dma_addr))
    {
        dma_set_mask(&dev->dev, saved_dma_mask);
        goto done;
    }

    dma_unmap_single(&dev->dev, dma_addr, 1, DMA_BIDIRECTIONAL);

    /*
     * From IBM: "For IODA2, native DMA bypass or KVM TCE-based implementation
     * of full 64-bit DMA support will establish a window in address-space
     * with the high 14 bits being constant and the bottom up-to-50 bits
     * varying with the mapping."
     *
     * Unfortunately, we don't have any good interfaces or definitions from
     * the kernel to get information about the DMA offset assigned by OS.
     * However, we have been told that the offset will be defined by the top
     * 14 bits of the address, and bits 40-49 will not vary for any DMA
     * mappings until 1TB of system memory is surpassed; this limitation is
     * essential for us to function properly since our current GPUs only
     * support 40 physical address bits. We are in a fragile place where we
     * need to tell the OS that we're capable of 64-bit addressing, while
     * relying on the assumption that the top 24 bits will not vary in this
     * case.
     *
     * The way we try to compute the window, then, is mask the trial mapping
     * against the DMA capabilities of the device. That way, devices with
     * greater addressing capabilities will only take the bits it needs to
     * define the window.
     */
    start = dma_addr & ~(saved_dma_mask);

done:
#endif
    return start;
}

void NV_API_CALL nv_pci_trigger_recovery(
     nv_state_t *nv
)
{
#if defined(NV_PCI_ERROR_RECOVERY)
    nv_linux_state_t *nvl       = NV_GET_NVL_FROM_NV_STATE(nv);

    /*
     * Calling readl() will allow the kernel to check its state for the
     * device and update it accordingly. This needs to be done before
     * checking if the PCI channel is offline, so that we don't check
     * stale state.
     *
     * This will also kick off the recovery process for the device.
     */
    if (readl(nv->regs->map) == ~((NvU32)0))
    {
        if (pci_channel_offline(nvl->dev))
        {
            nv_printf(NV_DBG_ERRORS,
                "NVRM: PCI channel for device " NV_PCI_DEV_FMT " is offline\n",
                NV_PCI_DEV_FMT_ARGS(nv));
        }
    } 
#endif
}

RM_STATUS NV_API_CALL nv_set_primary_vga_status(
    nv_state_t *nv
)
{
    /* IORESOURCE_ROM_SHADOW wasn't added until 2.6.10 */
#if defined(IORESOURCE_ROM_SHADOW)
    nv_linux_state_t *nvl;
    struct pci_dev *dev;

    nvl = NV_GET_NVL_FROM_NV_STATE(nv);
    dev = nvl->dev;

    nv->primary_vga = ((NV_PCI_RESOURCE_FLAGS(dev, PCI_ROM_RESOURCE) &
        IORESOURCE_ROM_SHADOW) == IORESOURCE_ROM_SHADOW);
    return RM_OK;
#else
    return RM_ERR_NOT_SUPPORTED;
#endif
}

````

## Full Trace Log

````log
debug: parse_git_mode_changes: found 0 mode change(s)

Found 9 patch operation(s) to perform.
Fuzzy matching enabled with threshold: 0.70
debug: apply_patches_to_dir: applying 9 patch(es) to '.' (dry_run=true, fuzz=0.70)
debug:   [1/9] Applying patch for 'nv-linux.h' (1 hunk(s))
Applying patch to: nv-linux.h
debug:   apply_patch_to_file: target_dir='.', hunks=1, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'nv-linux.h'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("nv-linux.h")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'nv-linux.h' safely resolves to '<TARGET_DIR>/nv-linux.h'
debug:   Resolved safe target path: '<TARGET_DIR>/nv-linux.h'
debug:   Target file exists: '<TARGET_DIR>/nv-linux.h'. Reading content...
trace:     Read 90154 bytes (2382 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'nv-linux.h' (1 hunks), original content: 90154 bytes
debug:   apply_patch_to_lines called with 2382 lines of original content.
debug: resolve_hunk_line_hints: evaluating 1 hunk(s) across 2382 target lines
trace: Hunk::get_match_block: extracted 11 match line(s)
trace:   Hunk 1: already has explicit line hint 1702
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 1/1 hunk(s) have anchors.
debug: HunkApplier: initialized with 1 hunk(s) across 2382 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 22 line(s) against target with 2382 line(s)
trace: Hunk::get_match_block: extracted 11 match line(s)
trace:   Match block: ["typedef struct nv_work_s {", "    nv_task_t task;", "    void *data;", "} nv_work_t;", "", "#define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)", "#define NV_TASKQUEUE_FLUSH()                           \\", "    flush_scheduled_work();", "#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)", "#define NV_TASKQUEUE_INIT(tq,handler,data)             \\", "    {                                                  \\"]
trace: Hunk::get_replace_block: extracted 19 replacement line(s)
trace:   Replace block: ["typedef struct nv_work_s {", "    nv_task_t task;", "    void *data;", "} nv_work_t;", "", "int NV_API_CALL nv_workqueue_init(void);", "void NV_API_CALL nv_workqueue_shutdown(void);", "int NV_API_CALL nv_workqueue_schedule(nv_task_t *work);", "void NV_API_CALL nv_workqueue_complete(void);", "void NV_API_CALL nv_workqueue_flush(void);", "", "int nvidia_340xx_wq_queue(nv_task_t *work);", "void nvidia_340xx_wq_flush(void);", "", "#define NV_TASKQUEUE_SCHEDULE(work) nv_workqueue_schedule(work)", "#define NV_TASKQUEUE_FLUSH() nv_workqueue_flush()", "#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)", "#define NV_TASKQUEUE_INIT(tq,handler,data)             \\", "    {                                                  \\"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 11 match line(s)
trace: Hunk::required_match_span: calculated required match span as 3 line(s) (first_match_idx=Some(5), last_match_idx=Some(7))
trace: DefaultHunkFinder::find_candidate_locations: match block len=11, required_match_span=3, target lines=2382
trace:   find_hunk_location_internal: match_block has 11 lines (entropy=true), target has 2382 lines
trace:   find_hunk_location_internal called for a hunk with 11 lines to match against 2382 target lines.
trace:     Attempting exact match for hunk (match block has 11 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1702), entropy=true
trace:       Found 1 exact match candidate at index: 1701
trace:     tie_break: Only one match found for 'exact' match at index 1701. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1701.
trace:   Pruned candidates by min_span 3: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1701, length: 11 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1701, length: 11 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1702 (length 11), match_type=Exact, total target lines=2382.
trace: Hunk::get_match_block: extracted 11 match line(s)
trace:     Match block lines: 11 | Total hunk lines: 22
trace:     Target slice to replace: ["typedef struct nv_work_s {", "    nv_task_t task;", "    void *data;", "} nv_work_t;", "", "#define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)", "#define NV_TASKQUEUE_FLUSH()                           \\", "    flush_scheduled_work();", "#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)", "#define NV_TASKQUEUE_INIT(tq,handler,data)             \\", "    {                                                  \\"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 19 line(s) to replace 11 line(s).
trace:     Replacement block content: ["typedef struct nv_work_s {", "    nv_task_t task;", "    void *data;", "} nv_work_t;", "", "int NV_API_CALL nv_workqueue_init(void);", "void NV_API_CALL nv_workqueue_shutdown(void);", "int NV_API_CALL nv_workqueue_schedule(nv_task_t *work);", "void NV_API_CALL nv_workqueue_complete(void);", "void NV_API_CALL nv_workqueue_flush(void);", "", "int nvidia_340xx_wq_queue(nv_task_t *work);", "void nvidia_340xx_wq_flush(void);", "", "#define NV_TASKQUEUE_SCHEDULE(work) nv_workqueue_schedule(work)", "#define NV_TASKQUEUE_FLUSH() nv_workqueue_flush()", "#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)", "#define NV_TASKQUEUE_INIT(tq,handler,data)             \\", "    {                                                  \\"]
trace:   Splicing final replacement block into target lines: range [1701..1712], replacement line count=19
  try_apply_hunk_at_location: successfully spliced hunk at line 1702 (replaced 11 line(s), resulting target lines=2390)
trace:     Replaced lines: ["typedef struct nv_work_s {", "    nv_task_t task;", "    void *data;", "} nv_work_t;", "", "#define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)", "#define NV_TASKQUEUE_FLUSH()                           \\", "    flush_scheduled_work();", "#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)", "#define NV_TASKQUEUE_INIT(tq,handler,data)             \\", "    {                                                  \\"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1701, length: 11 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 1701, length: 11 }, match_type: Exact, replaced_lines: ["typedef struct nv_work_s {", "    nv_task_t task;", "    void *data;", "} nv_work_t;", "", "#define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)", "#define NV_TASKQUEUE_FLUSH()                           \\", "    flush_scheduled_work();", "#if (NV_INIT_WORK_ARGUMENT_COUNT == 2)", "#define NV_TASKQUEUE_INIT(tq,handler,data)             \\", "    {                                                  \\"] }
trace:   HunkApplier: hunk 1 applied at line 1702 (len=11), delta=8, target lines now=2390
  Applying Hunk 1/1...
debug:     Successfully applied Hunk 1 at line 1702 via Exact
trace:     Replaced lines:
trace:       - typedef struct nv_work_s {
trace:       -     nv_task_t task;
trace:       -     void *data;
trace:       - } nv_work_t;
trace:       - 
trace:       - #define NV_TASKQUEUE_SCHEDULE(work) schedule_work(work)
trace:       - #define NV_TASKQUEUE_FLUSH()                           \
trace:       -     flush_scheduled_work();
trace:       - #if (NV_INIT_WORK_ARGUMENT_COUNT == 2)
trace:       - #define NV_TASKQUEUE_INIT(tq,handler,data)             \
trace:       -     {                                                  \
debug: HunkApplier::into_content: assembling final content from 2390 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 90439 bytes (2390 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'nv-linux.h' (1 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [2/9] Applying patch for 'nv.h' (1 hunk(s))
Applying patch to: nv.h
debug:   apply_patch_to_file: target_dir='.', hunks=1, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'nv.h'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("nv.h")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'nv.h' safely resolves to '<TARGET_DIR>/nv.h'
debug:   Resolved safe target path: '<TARGET_DIR>/nv.h'
debug:   Target file exists: '<TARGET_DIR>/nv.h'. Reading content...
trace:     Read 30401 bytes (747 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'nv.h' (1 hunks), original content: 30401 bytes
debug:   apply_patch_to_lines called with 747 lines of original content.
debug: resolve_hunk_line_hints: evaluating 1 hunk(s) across 747 target lines
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Hunk 1: already has explicit line hint 388
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 1/1 hunk(s) have anchors.
debug: HunkApplier: initialized with 1 hunk(s) across 747 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 6 line(s) against target with 747 line(s)
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Match block: ["#define NV_FLAG_SKIP_CFG_CHECK         0x2000", "#define NV_FLAG_UNBIND_LOCK            0x4000", "", "#define NV_PM_ACPI_HIBERNATE    0x0001", "#define NV_PM_ACPI_STANDBY      0x0002"]
trace: Hunk::get_replace_block: extracted 6 replacement line(s)
trace:   Replace block: ["#define NV_FLAG_SKIP_CFG_CHECK         0x2000", "#define NV_FLAG_UNBIND_LOCK            0x4000", "#define NV_FLAG_GVI_STOPPING           0x8000", "", "#define NV_PM_ACPI_HIBERNATE    0x0001", "#define NV_PM_ACPI_STANDBY      0x0002"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 5 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(1), last_match_idx=Some(1))
trace: DefaultHunkFinder::find_candidate_locations: match block len=5, required_match_span=1, target lines=747
trace:   find_hunk_location_internal: match_block has 5 lines (entropy=true), target has 747 lines
trace:   find_hunk_location_internal called for a hunk with 5 lines to match against 747 target lines.
trace:     Attempting exact match for hunk (match block has 5 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(388), entropy=true
trace:       Found 1 exact match candidate at index: 389
trace:     tie_break: Only one match found for 'exact' match at index 389. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 389.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 389, length: 5 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 389, length: 5 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 390 (length 5), match_type=Exact, total target lines=747.
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:     Match block lines: 5 | Total hunk lines: 6
trace:     Target slice to replace: ["#define NV_FLAG_SKIP_CFG_CHECK         0x2000", "#define NV_FLAG_UNBIND_LOCK            0x4000", "", "#define NV_PM_ACPI_HIBERNATE    0x0001", "#define NV_PM_ACPI_STANDBY      0x0002"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 6 line(s) to replace 5 line(s).
trace:     Replacement block content: ["#define NV_FLAG_SKIP_CFG_CHECK         0x2000", "#define NV_FLAG_UNBIND_LOCK            0x4000", "#define NV_FLAG_GVI_STOPPING           0x8000", "", "#define NV_PM_ACPI_HIBERNATE    0x0001", "#define NV_PM_ACPI_STANDBY      0x0002"]
trace:   Splicing final replacement block into target lines: range [389..394], replacement line count=6
  try_apply_hunk_at_location: successfully spliced hunk at line 390 (replaced 5 line(s), resulting target lines=748)
trace:     Replaced lines: ["#define NV_FLAG_SKIP_CFG_CHECK         0x2000", "#define NV_FLAG_UNBIND_LOCK            0x4000", "", "#define NV_PM_ACPI_HIBERNATE    0x0001", "#define NV_PM_ACPI_STANDBY      0x0002"]
debug:   Candidate 1/1 at HunkLocation { start_index: 389, length: 5 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 389, length: 5 }, match_type: Exact, replaced_lines: ["#define NV_FLAG_SKIP_CFG_CHECK         0x2000", "#define NV_FLAG_UNBIND_LOCK            0x4000", "", "#define NV_PM_ACPI_HIBERNATE    0x0001", "#define NV_PM_ACPI_STANDBY      0x0002"] }
trace:   HunkApplier: hunk 1 applied at line 390 (len=5), delta=1, target lines now=748
  Applying Hunk 1/1...
debug:     Successfully applied Hunk 1 at line 390 via Exact
trace:     Replaced lines:
trace:       - #define NV_FLAG_SKIP_CFG_CHECK         0x2000
trace:       - #define NV_FLAG_UNBIND_LOCK            0x4000
trace:       - 
trace:       - #define NV_PM_ACPI_HIBERNATE    0x0001
trace:       - #define NV_PM_ACPI_STANDBY      0x0002
debug: HunkApplier::into_content: assembling final content from 748 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 30447 bytes (748 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'nv.h' (1 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [3/9] Applying patch for 'Makefile' (1 hunk(s))
Applying patch to: Makefile
debug:   apply_patch_to_file: target_dir='.', hunks=1, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'Makefile'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("Makefile")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'Makefile' safely resolves to '<TARGET_DIR>/Makefile'
debug:   Resolved safe target path: '<TARGET_DIR>/Makefile'
debug:   Target file exists: '<TARGET_DIR>/Makefile'. Reading content...
trace:     Read 7421 bytes (236 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'Makefile' (1 hunks), original content: 7421 bytes
debug:   apply_patch_to_lines called with 236 lines of original content.
debug: resolve_hunk_line_hints: evaluating 1 hunk(s) across 236 target lines
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Hunk 1: already has explicit line hint 205
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 1/1 hunk(s) have anchors.
debug: HunkApplier: initialized with 1 hunk(s) across 236 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 15 line(s) against target with 236 line(s)
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Match block: ["src ?= .", "include $(src)/nvidia-modules-common.mk", "", "#", "# Generate multiple targets at runtime depending on the items present in"]
trace: Hunk::get_replace_block: extracted 15 replacement line(s)
trace:   Replace block: ["src ?= .", "include $(src)/nvidia-modules-common.mk", "", "# Build the helper once for a normal module, or alongside the frontend in", "# multiple-instance mode. Do not rebuild it concurrently for every instance.", "ifeq ($(NV_MODULE_SUFFIX),)", "obj-m += nvidia-340xx-wq.o", "nvidia-340xx-wq-y := nv-workqueue.o", "else ifeq ($(NV_MODULE_SUFFIX),frontend)", "obj-m += nvidia-340xx-wq.o", "nvidia-340xx-wq-y := nv-workqueue.o", "endif", "", "#", "# Generate multiple targets at runtime depending on the items present in"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 5 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(1), last_match_idx=Some(1))
trace: DefaultHunkFinder::find_candidate_locations: match block len=5, required_match_span=1, target lines=236
trace:   find_hunk_location_internal: match_block has 5 lines (entropy=true), target has 236 lines
trace:   find_hunk_location_internal called for a hunk with 5 lines to match against 236 target lines.
trace:     Attempting exact match for hunk (match block has 5 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(205), entropy=true
trace:       Found 1 exact match candidate at index: 201
trace:     tie_break: Only one match found for 'exact' match at index 201. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 201.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 201, length: 5 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 201, length: 5 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 202 (length 5), match_type=Exact, total target lines=236.
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:     Match block lines: 5 | Total hunk lines: 15
trace:     Target slice to replace: ["src ?= .", "include $(src)/nvidia-modules-common.mk", "", "#", "# Generate multiple targets at runtime depending on the items present in"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 15 line(s) to replace 5 line(s).
trace:     Replacement block content: ["src ?= .", "include $(src)/nvidia-modules-common.mk", "", "# Build the helper once for a normal module, or alongside the frontend in", "# multiple-instance mode. Do not rebuild it concurrently for every instance.", "ifeq ($(NV_MODULE_SUFFIX),)", "obj-m += nvidia-340xx-wq.o", "nvidia-340xx-wq-y := nv-workqueue.o", "else ifeq ($(NV_MODULE_SUFFIX),frontend)", "obj-m += nvidia-340xx-wq.o", "nvidia-340xx-wq-y := nv-workqueue.o", "endif", "", "#", "# Generate multiple targets at runtime depending on the items present in"]
trace:   Splicing final replacement block into target lines: range [201..206], replacement line count=15
  try_apply_hunk_at_location: successfully spliced hunk at line 202 (replaced 5 line(s), resulting target lines=246)
trace:     Replaced lines: ["src ?= .", "include $(src)/nvidia-modules-common.mk", "", "#", "# Generate multiple targets at runtime depending on the items present in"]
debug:   Candidate 1/1 at HunkLocation { start_index: 201, length: 5 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 201, length: 5 }, match_type: Exact, replaced_lines: ["src ?= .", "include $(src)/nvidia-modules-common.mk", "", "#", "# Generate multiple targets at runtime depending on the items present in"] }
trace:   HunkApplier: hunk 1 applied at line 202 (len=5), delta=10, target lines now=246
  Applying Hunk 1/1...
debug:     Successfully applied Hunk 1 at line 202 via Exact
trace:     Replaced lines:
trace:       - src ?= .
trace:       - include $(src)/nvidia-modules-common.mk
trace:       - 
trace:       - #
trace:       - # Generate multiple targets at runtime depending on the items present in
debug: HunkApplier::into_content: assembling final content from 246 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 7774 bytes (246 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'Makefile' (1 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [4/9] Applying patch for 'nvidia-modules-common.mk' (5 hunk(s))
Applying patch to: nvidia-modules-common.mk
debug:   apply_patch_to_file: target_dir='.', hunks=5, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'nvidia-modules-common.mk'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("nvidia-modules-common.mk")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'nvidia-modules-common.mk' safely resolves to '<TARGET_DIR>/nvidia-modules-common.mk'
debug:   Resolved safe target path: '<TARGET_DIR>/nvidia-modules-common.mk'
debug:   Target file exists: '<TARGET_DIR>/nvidia-modules-common.mk'. Reading content...
trace:     Read 11493 bytes (412 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'nvidia-modules-common.mk' (5 hunks), original content: 11493 bytes
debug:   apply_patch_to_lines called with 412 lines of original content.
debug: resolve_hunk_line_hints: evaluating 5 hunk(s) across 412 target lines
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Hunk 1: already has explicit line hint 127
trace: Hunk::get_match_block: extracted 9 match line(s)
trace:   Hunk 2: already has explicit line hint 316
trace: Hunk::get_match_block: extracted 12 match line(s)
trace:   Hunk 3: already has explicit line hint 334
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Hunk 4: already has explicit line hint 350
trace: Hunk::get_match_block: extracted 3 match line(s)
trace:   Hunk 5: already has explicit line hint 394
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 5/5 hunk(s) have anchors.
debug: HunkApplier: initialized with 5 hunk(s) across 412 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 8 line(s) against target with 412 line(s)
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Match block: ["MODULE_OBJECT := $(MODULE_NAME).ko", "", "ifneq ($(KERNELRELEASE),)", "# Begin of Kbuild section"]
trace: Hunk::get_replace_block: extracted 8 replacement line(s)
trace:   Replace block: ["MODULE_OBJECT := $(MODULE_NAME).ko", "NVIDIA_MODULE_OBJECTS := $(MODULE_OBJECT)", "ifeq ($(MODULE_BASENAME),nvidia)", "NVIDIA_MODULE_OBJECTS += nvidia-340xx-wq.ko", "endif", "", "ifneq ($(KERNELRELEASE),)", "# Begin of Kbuild section"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 4 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(0), last_match_idx=Some(0))
trace: DefaultHunkFinder::find_candidate_locations: match block len=4, required_match_span=1, target lines=412
trace:   find_hunk_location_internal: match_block has 4 lines (entropy=true), target has 412 lines
trace:   find_hunk_location_internal called for a hunk with 4 lines to match against 412 target lines.
trace:     Attempting exact match for hunk (match block has 4 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(127), entropy=true
trace:       Found 1 exact match candidate at index: 129
trace:     tie_break: Only one match found for 'exact' match at index 129. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 129.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 129, length: 4 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 129, length: 4 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 130 (length 4), match_type=Exact, total target lines=412.
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:     Match block lines: 4 | Total hunk lines: 8
trace:     Target slice to replace: ["MODULE_OBJECT := $(MODULE_NAME).ko", "", "ifneq ($(KERNELRELEASE),)", "# Begin of Kbuild section"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 8 line(s) to replace 4 line(s).
trace:     Replacement block content: ["MODULE_OBJECT := $(MODULE_NAME).ko", "NVIDIA_MODULE_OBJECTS := $(MODULE_OBJECT)", "ifeq ($(MODULE_BASENAME),nvidia)", "NVIDIA_MODULE_OBJECTS += nvidia-340xx-wq.ko", "endif", "", "ifneq ($(KERNELRELEASE),)", "# Begin of Kbuild section"]
trace:   Splicing final replacement block into target lines: range [129..133], replacement line count=8
  try_apply_hunk_at_location: successfully spliced hunk at line 130 (replaced 4 line(s), resulting target lines=416)
trace:     Replaced lines: ["MODULE_OBJECT := $(MODULE_NAME).ko", "", "ifneq ($(KERNELRELEASE),)", "# Begin of Kbuild section"]
debug:   Candidate 1/1 at HunkLocation { start_index: 129, length: 4 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 129, length: 4 }, match_type: Exact, replaced_lines: ["MODULE_OBJECT := $(MODULE_NAME).ko", "", "ifneq ($(KERNELRELEASE),)", "# Begin of Kbuild section"] }
trace:   HunkApplier: hunk 1 applied at line 130 (len=4), delta=4, target lines now=416
  Applying Hunk 1/5...
debug:     Successfully applied Hunk 1 at line 130 via Exact
trace:     Replaced lines:
trace:       - MODULE_OBJECT := $(MODULE_NAME).ko
trace:       - 
trace:       - ifneq ($(KERNELRELEASE),)
trace:       - # Begin of Kbuild section
trace:   HunkApplier: shifting hunk 2 line hint from 316 to 320 (cumulative delta=4)
debug: apply_hunk_to_lines: applying hunk with 11 line(s) against target with 416 line(s)
trace: Hunk::get_match_block: extracted 9 match line(s)
trace:   Match block: ["# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA", "# kernel module case only the specified module is built and signed.", "#", "", "module-sign: $(MODULE_OBJECT)", "\t$(NVQ)if [ -z \"$(MODSECKEY)\" ] || [ -z \"$(MODPUBKEY)\" ]; then \\", "\t echo \"ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!\"; \\", "\t exit 1; \\", "\telif ! [ -f \"$(MODSECKEY)\" ]; then \\"]
trace: Hunk::get_replace_block: extracted 9 replacement line(s)
trace:   Replace block: ["# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA", "# kernel module case only the specified module is built and signed.", "#", "", "module-sign: module", "\t$(NVQ)if [ -z \"$(MODSECKEY)\" ] || [ -z \"$(MODPUBKEY)\" ]; then \\", "\t echo \"ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!\"; \\", "\t exit 1; \\", "\telif ! [ -f \"$(MODSECKEY)\" ]; then \\"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 9 match line(s)
trace: Hunk::required_match_span: calculated required match span as 2 line(s) (first_match_idx=Some(4), last_match_idx=Some(5))
trace: DefaultHunkFinder::find_candidate_locations: match block len=9, required_match_span=2, target lines=416
trace:   find_hunk_location_internal: match_block has 9 lines (entropy=true), target has 416 lines
trace:   find_hunk_location_internal called for a hunk with 9 lines to match against 416 target lines.
trace:     Attempting exact match for hunk (match block has 9 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(320), entropy=true
trace:       Found 1 exact match candidate at index: 318
trace:     tie_break: Only one match found for 'exact' match at index 318. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 318.
trace:   Pruned candidates by min_span 2: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 318, length: 9 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 318, length: 9 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 319 (length 9), match_type=Exact, total target lines=416.
trace: Hunk::get_match_block: extracted 9 match line(s)
trace:     Match block lines: 9 | Total hunk lines: 11
trace:     Target slice to replace: ["# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA", "# kernel module case only the specified module is built and signed.", "#", "", "module-sign: $(MODULE_OBJECT)", "\t$(NVQ)if [ -z \"$(MODSECKEY)\" ] || [ -z \"$(MODPUBKEY)\" ]; then \\", "\t echo \"ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!\"; \\", "\t exit 1; \\", "\telif ! [ -f \"$(MODSECKEY)\" ]; then \\"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 9 line(s) to replace 9 line(s).
trace:     Replacement block content: ["# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA", "# kernel module case only the specified module is built and signed.", "#", "", "module-sign: module", "\t$(NVQ)if [ -z \"$(MODSECKEY)\" ] || [ -z \"$(MODPUBKEY)\" ]; then \\", "\t echo \"ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!\"; \\", "\t exit 1; \\", "\telif ! [ -f \"$(MODSECKEY)\" ]; then \\"]
trace:   Splicing final replacement block into target lines: range [318..327], replacement line count=9
  try_apply_hunk_at_location: successfully spliced hunk at line 319 (replaced 9 line(s), resulting target lines=416)
trace:     Replaced lines: ["# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA", "# kernel module case only the specified module is built and signed.", "#", "", "module-sign: $(MODULE_OBJECT)", "\t$(NVQ)if [ -z \"$(MODSECKEY)\" ] || [ -z \"$(MODPUBKEY)\" ]; then \\", "\t echo \"ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!\"; \\", "\t exit 1; \\", "\telif ! [ -f \"$(MODSECKEY)\" ]; then \\"]
debug:   Candidate 1/1 at HunkLocation { start_index: 318, length: 9 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 2 application outcome: Applied { location: HunkLocation { start_index: 318, length: 9 }, match_type: Exact, replaced_lines: ["# Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA", "# kernel module case only the specified module is built and signed.", "#", "", "module-sign: $(MODULE_OBJECT)", "\t$(NVQ)if [ -z \"$(MODSECKEY)\" ] || [ -z \"$(MODPUBKEY)\" ]; then \\", "\t echo \"ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!\"; \\", "\t exit 1; \\", "\telif ! [ -f \"$(MODSECKEY)\" ]; then \\"] }
trace:   HunkApplier: hunk 2 applied at line 319 (len=9), delta=0, target lines now=416
  Applying Hunk 2/5...
debug:     Successfully applied Hunk 2 at line 319 via Exact
trace:     Replaced lines:
trace:       - # Sign the NVIDIA kernel module with the provided key. In the multiple NVIDIA
trace:       - # kernel module case only the specified module is built and signed.
trace:       - #
trace:       - 
trace:       - module-sign: $(MODULE_OBJECT)
trace:       - 	$(NVQ)if [ -z "$(MODSECKEY)" ] || [ -z "$(MODPUBKEY)" ]; then \
trace:       - 	 echo "ERROR: MODSECKEY and MODPUBKEY must be set to sign modules!"; \
trace:       - 	 exit 1; \
trace:       - 	elif ! [ -f "$(MODSECKEY)" ]; then \
trace:   HunkApplier: shifting hunk 3 line hint from 334 to 338 (cumulative delta=4)
debug: apply_hunk_to_lines: applying hunk with 22 line(s) against target with 416 line(s)
trace: Hunk::get_match_block: extracted 12 match line(s)
trace:   Match block: ["\tHASH=$(CONFIG_MODULE_SIG_HASH); \\", " if [ -z \"$$HASH\" ]; then \\", "\t HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\\\"//g); \\", "\tfi; \\", "\tif [ $$? -eq 0 ] && [ -n $$HASH ]; then \\", "\t \"$(MOD_SIGN_CMD)\" $$HASH \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \\", " \"$(MODULE_OBJECT)\"; \\", "\t if [ $$? -eq 0 ]; then \\", "\t exit 0; \\", "\t fi; \\", "\tfi; \\", "\t\"$(MOD_SIGN_CMD)\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" $(MODULE_OBJECT)"]
trace: Hunk::get_replace_block: extracted 14 replacement line(s)
trace:   Replace block: ["\tHASH=$(CONFIG_MODULE_SIG_HASH); \\", "\tHASH_RC=0; \\", " if [ -z \"$$HASH\" ]; then \\", "\t HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\\\"//g); \\", "\t HASH_RC=$$?; \\", "\tfi; \\", "\tfor MODULE in $(NVIDIA_MODULE_OBJECTS); do \\", "\t if [ $$HASH_RC -eq 0 ] && [ -n \"$$HASH\" ]; then \\", "\t  if \"$(MOD_SIGN_CMD)\" \"$$HASH\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \"$$MODULE\"; then \\", "\t   continue; \\", "\t  fi; \\", "\t fi; \\", "\t \"$(MOD_SIGN_CMD)\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \"$$MODULE\" || exit $$?; \\", "\tdone"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 12 match line(s)
trace: Hunk::required_match_span: calculated required match span as 12 line(s) (first_match_idx=Some(0), last_match_idx=Some(11))
trace: DefaultHunkFinder::find_candidate_locations: match block len=12, required_match_span=12, target lines=416
trace:   find_hunk_location_internal: match_block has 12 lines (entropy=true), target has 416 lines
trace:   find_hunk_location_internal called for a hunk with 12 lines to match against 416 target lines.
trace:     Attempting exact match for hunk (match block has 12 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(338), entropy=true
trace:       Found 1 exact match candidate at index: 336
trace:     tie_break: Only one match found for 'exact' match at index 336. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 336.
trace:   Pruned candidates by min_span 12: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 336, length: 12 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 336, length: 12 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 337 (length 12), match_type=Exact, total target lines=416.
trace: Hunk::get_match_block: extracted 12 match line(s)
trace:     Match block lines: 12 | Total hunk lines: 22
trace:     Target slice to replace: ["\tHASH=$(CONFIG_MODULE_SIG_HASH); \\", " if [ -z \"$$HASH\" ]; then \\", "\t HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\\\"//g); \\", "\tfi; \\", "\tif [ $$? -eq 0 ] && [ -n $$HASH ]; then \\", "\t \"$(MOD_SIGN_CMD)\" $$HASH \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \\", " \"$(MODULE_OBJECT)\"; \\", "\t if [ $$? -eq 0 ]; then \\", "\t exit 0; \\", "\t fi; \\", "\tfi; \\", "\t\"$(MOD_SIGN_CMD)\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" $(MODULE_OBJECT)"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 14 line(s) to replace 12 line(s).
trace:     Replacement block content: ["\tHASH=$(CONFIG_MODULE_SIG_HASH); \\", "\tHASH_RC=0; \\", " if [ -z \"$$HASH\" ]; then \\", "\t HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\\\"//g); \\", "\t HASH_RC=$$?; \\", "\tfi; \\", "\tfor MODULE in $(NVIDIA_MODULE_OBJECTS); do \\", "\t if [ $$HASH_RC -eq 0 ] && [ -n \"$$HASH\" ]; then \\", "\t  if \"$(MOD_SIGN_CMD)\" \"$$HASH\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \"$$MODULE\"; then \\", "\t   continue; \\", "\t  fi; \\", "\t fi; \\", "\t \"$(MOD_SIGN_CMD)\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \"$$MODULE\" || exit $$?; \\", "\tdone"]
trace:   Splicing final replacement block into target lines: range [336..348], replacement line count=14
  try_apply_hunk_at_location: successfully spliced hunk at line 337 (replaced 12 line(s), resulting target lines=418)
trace:     Replaced lines: ["\tHASH=$(CONFIG_MODULE_SIG_HASH); \\", " if [ -z \"$$HASH\" ]; then \\", "\t HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\\\"//g); \\", "\tfi; \\", "\tif [ $$? -eq 0 ] && [ -n $$HASH ]; then \\", "\t \"$(MOD_SIGN_CMD)\" $$HASH \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \\", " \"$(MODULE_OBJECT)\"; \\", "\t if [ $$? -eq 0 ]; then \\", "\t exit 0; \\", "\t fi; \\", "\tfi; \\", "\t\"$(MOD_SIGN_CMD)\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" $(MODULE_OBJECT)"]
debug:   Candidate 1/1 at HunkLocation { start_index: 336, length: 12 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 3 application outcome: Applied { location: HunkLocation { start_index: 336, length: 12 }, match_type: Exact, replaced_lines: ["\tHASH=$(CONFIG_MODULE_SIG_HASH); \\", " if [ -z \"$$HASH\" ]; then \\", "\t HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\\\"//g); \\", "\tfi; \\", "\tif [ $$? -eq 0 ] && [ -n $$HASH ]; then \\", "\t \"$(MOD_SIGN_CMD)\" $$HASH \"$(MODSECKEY)\" \"$(MODPUBKEY)\" \\", " \"$(MODULE_OBJECT)\"; \\", "\t if [ $$? -eq 0 ]; then \\", "\t exit 0; \\", "\t fi; \\", "\tfi; \\", "\t\"$(MOD_SIGN_CMD)\" \"$(MODSECKEY)\" \"$(MODPUBKEY)\" $(MODULE_OBJECT)"] }
trace:   HunkApplier: hunk 3 applied at line 337 (len=12), delta=2, target lines now=418
  Applying Hunk 3/5...
debug:     Successfully applied Hunk 3 at line 337 via Exact
trace:     Replaced lines:
trace:       - 	HASH=$(CONFIG_MODULE_SIG_HASH); \
trace:       -  if [ -z "$$HASH" ]; then \
trace:       - 	 HASH=$$($(CONFTEST) guess_module_signing_hash | sed s/\"//g); \
trace:       - 	fi; \
trace:       - 	if [ $$? -eq 0 ] && [ -n $$HASH ]; then \
trace:       - 	 "$(MOD_SIGN_CMD)" $$HASH "$(MODSECKEY)" "$(MODPUBKEY)" \
trace:       -  "$(MODULE_OBJECT)"; \
trace:       - 	 if [ $$? -eq 0 ]; then \
trace:       - 	 exit 0; \
trace:       - 	 fi; \
trace:       - 	fi; \
trace:       - 	"$(MOD_SIGN_CMD)" "$(MODSECKEY)" "$(MODPUBKEY)" $(MODULE_OBJECT)
trace:   HunkApplier: shifting hunk 4 line hint from 350 to 356 (cumulative delta=6)
debug: apply_hunk_to_lines: applying hunk with 5 line(s) against target with 418 line(s)
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Match block: ["module-install: suser-sanity-check module", "\t$(NVQ)mkdir -p $(MODULE_ROOT)/video; \\", "\tinstall -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \\", "\tPATH=\"$(PATH):/bin:/sbin\" depmod -a"]
trace: Hunk::get_replace_block: extracted 4 replacement line(s)
trace:   Replace block: ["module-install: suser-sanity-check module", "\t$(NVQ)mkdir -p $(MODULE_ROOT)/video; \\", "\tinstall -m 0664 -o root -g root $(NVIDIA_MODULE_OBJECTS) $(MODULE_ROOT)/video; \\", "\tPATH=\"$(PATH):/bin:/sbin\" depmod -a"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 4 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=4, required_match_span=1, target lines=418
trace:   find_hunk_location_internal: match_block has 4 lines (entropy=true), target has 418 lines
trace:   find_hunk_location_internal called for a hunk with 4 lines to match against 418 target lines.
trace:     Attempting exact match for hunk (match block has 4 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(356), entropy=true
trace:       Found 1 exact match candidate at index: 356
trace:     tie_break: Only one match found for 'exact' match at index 356. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 356.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 356, length: 4 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 356, length: 4 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 357 (length 4), match_type=Exact, total target lines=418.
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:     Match block lines: 4 | Total hunk lines: 5
trace:     Target slice to replace: ["module-install: suser-sanity-check module", "\t$(NVQ)mkdir -p $(MODULE_ROOT)/video; \\", "\tinstall -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \\", "\tPATH=\"$(PATH):/bin:/sbin\" depmod -a"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 4 line(s) to replace 4 line(s).
trace:     Replacement block content: ["module-install: suser-sanity-check module", "\t$(NVQ)mkdir -p $(MODULE_ROOT)/video; \\", "\tinstall -m 0664 -o root -g root $(NVIDIA_MODULE_OBJECTS) $(MODULE_ROOT)/video; \\", "\tPATH=\"$(PATH):/bin:/sbin\" depmod -a"]
trace:   Splicing final replacement block into target lines: range [356..360], replacement line count=4
  try_apply_hunk_at_location: successfully spliced hunk at line 357 (replaced 4 line(s), resulting target lines=418)
trace:     Replaced lines: ["module-install: suser-sanity-check module", "\t$(NVQ)mkdir -p $(MODULE_ROOT)/video; \\", "\tinstall -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \\", "\tPATH=\"$(PATH):/bin:/sbin\" depmod -a"]
debug:   Candidate 1/1 at HunkLocation { start_index: 356, length: 4 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 4 application outcome: Applied { location: HunkLocation { start_index: 356, length: 4 }, match_type: Exact, replaced_lines: ["module-install: suser-sanity-check module", "\t$(NVQ)mkdir -p $(MODULE_ROOT)/video; \\", "\tinstall -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \\", "\tPATH=\"$(PATH):/bin:/sbin\" depmod -a"] }
trace:   HunkApplier: hunk 4 applied at line 357 (len=4), delta=0, target lines now=418
  Applying Hunk 4/5...
debug:     Successfully applied Hunk 4 at line 357 via Exact
trace:     Replaced lines:
trace:       - module-install: suser-sanity-check module
trace:       - 	$(NVQ)mkdir -p $(MODULE_ROOT)/video; \
trace:       - 	install -m 0664 -o root -g root $(MODULE_OBJECT) $(MODULE_ROOT)/video; \
trace:       - 	PATH="$(PATH):/bin:/sbin" depmod -a
trace:   HunkApplier: shifting hunk 5 line hint from 394 to 400 (cumulative delta=6)
debug: apply_hunk_to_lines: applying hunk with 4 line(s) against target with 418 line(s)
trace: Hunk::get_match_block: extracted 3 match line(s)
trace:   Match block: ["\t$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)", "\t$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags", "\t$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*"]
trace: Hunk::get_replace_block: extracted 4 replacement line(s)
trace:   Replace block: ["\t$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)", "\t$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags", "\t$(NVQ)$(RM) -f nv-workqueue.o", "\t$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 3 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(1), last_match_idx=Some(1))
trace: DefaultHunkFinder::find_candidate_locations: match block len=3, required_match_span=1, target lines=418
trace:   find_hunk_location_internal: match_block has 3 lines (entropy=true), target has 418 lines
trace:   find_hunk_location_internal called for a hunk with 3 lines to match against 418 target lines.
trace:     Attempting exact match for hunk (match block has 3 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(400), entropy=true
trace:       Found 1 exact match candidate at index: 399
trace:     tie_break: Only one match found for 'exact' match at index 399. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 399.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 399, length: 3 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 399, length: 3 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 400 (length 3), match_type=Exact, total target lines=418.
trace: Hunk::get_match_block: extracted 3 match line(s)
trace:     Match block lines: 3 | Total hunk lines: 4
trace:     Target slice to replace: ["\t$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)", "\t$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags", "\t$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 4 line(s) to replace 3 line(s).
trace:     Replacement block content: ["\t$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)", "\t$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags", "\t$(NVQ)$(RM) -f nv-workqueue.o", "\t$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*"]
trace:   Splicing final replacement block into target lines: range [399..402], replacement line count=4
  try_apply_hunk_at_location: successfully spliced hunk at line 400 (replaced 3 line(s), resulting target lines=419)
trace:     Replaced lines: ["\t$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)", "\t$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags", "\t$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*"]
debug:   Candidate 1/1 at HunkLocation { start_index: 399, length: 3 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 5 application outcome: Applied { location: HunkLocation { start_index: 399, length: 3 }, match_type: Exact, replaced_lines: ["\t$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)", "\t$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags", "\t$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*"] }
trace:   HunkApplier: hunk 5 applied at line 400 (len=3), delta=1, target lines now=419
  Applying Hunk 5/5...
debug:     Successfully applied Hunk 5 at line 400 via Exact
trace:     Replaced lines:
trace:       - 	$(NVQ)$(RM) -f $(MODULE_GLUE_OBJS) $(KERNEL_GLUE_OBJS)
trace:       - 	$(NVQ)$(RM) -f build-in.o nv-linux*.o *.d .*.cmd .*.flags
trace:       - 	$(NVQ)$(RM) -f $(MODULE_NAME)*.o $(MODULE_NAME)*.ko*
debug: HunkApplier::into_content: assembling final content from 419 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 11728 bytes (419 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'nvidia-modules-common.mk' (5 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [5/9] Applying patch for 'dkms.conf' (1 hunk(s))
Applying patch to: dkms.conf
debug:   apply_patch_to_file: target_dir='.', hunks=1, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'dkms.conf'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("dkms.conf")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'dkms.conf' safely resolves to '<TARGET_DIR>/dkms.conf'
debug:   Resolved safe target path: '<TARGET_DIR>/dkms.conf'
debug:   Target file exists: '<TARGET_DIR>/dkms.conf'. Reading content...
trace:     Read 218 bytes (7 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'dkms.conf' (1 hunks), original content: 218 bytes
debug:   apply_patch_to_lines called with 7 lines of original content.
debug: resolve_hunk_line_hints: evaluating 1 hunk(s) across 7 target lines
trace: Hunk::get_match_block: extracted 3 match line(s)
trace:   Hunk 1: already has explicit line hint 10
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 1/1 hunk(s) have anchors.
debug: HunkApplier: initialized with 1 hunk(s) across 7 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 6 line(s) against target with 7 line(s)
trace: Hunk::get_match_block: extracted 3 match line(s)
trace:   Match block: ["DEST_MODULE_LOCATION[1]=\"/kernel/drivers/video\"", "MAKE[0]+=\"; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm module KERNEL_UNAME=${kernelver} KBUILD_EXTMOD=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build/uvm\"", "clean+=\"; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm clean\""]
trace: Hunk::get_replace_block: extracted 6 replacement line(s)
trace:   Replace block: ["DEST_MODULE_LOCATION[1]=\"/kernel/drivers/video\"", "MAKE[0]+=\"; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm module KERNEL_UNAME=${kernelver} KBUILD_EXTMOD=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build/uvm\"", "clean+=\"; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm clean\"", "BUILT_MODULE_NAME[2]=\"nvidia-340xx-wq\"", "BUILT_MODULE_LOCATION[2]=\".\"", "DEST_MODULE_LOCATION[2]=\"/kernel/drivers/video\""]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 3 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=3, required_match_span=1, target lines=7
trace:   find_hunk_location_internal: match_block has 3 lines (entropy=true), target has 7 lines
trace:   find_hunk_location_internal called for a hunk with 3 lines to match against 7 target lines.
trace:     Attempting exact match for hunk (match block has 3 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(10), entropy=true
trace:       No exact matches found.
trace:     Strategy 1 (Exact): no exact match found.
trace:     Attempting exact match (ignoring trailing whitespace) for hunk (match block has 3 line(s))...
trace: tie_break_with_line_number: strategy='exact (ignoring whitespace)', hint=Some(10), entropy=true
trace:       No exact (ignoring whitespace) matches found.
trace:     Strategy 2 (Whitespace-insensitive): no match found.
debug:     Strategy 3 (Fuzzy): beginning flexible window fuzzy search (threshold=0.70, match block len=0.7)
trace:       Hunk match block (3 lines): ["DEST_MODULE_LOCATION[1]=\"/kernel/drivers/video\"", "MAKE[0]+=\"; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm module KERNEL_UNAME=${kernelver} KBUILD_EXTMOD=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build/uvm\"", "clean+=\"; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm clean\""]
trace:       Searching with window sizes from 1 to 10 (hunk size: 3, fuzz distance: 7)
debug:       find_search_ranges: analyzing 3 match line(s) against 7 target line(s).
trace:         Identified 3 high-entropy candidate anchor line(s) (search_radius=15, max candidates to test=100)
debug:       No suitable anchor line found with <= 5 occurrences. Falling back to full file scan (0..7).
trace:         Full file scan range: [0..7]
trace:     Using search ranges: [(0, 7)]
debug:       compute_scored_windows (parallel): evaluating 28 candidate window(s) across 1 range(s) (window lengths 1..=10)
trace:         Match block length: 3, Target line count: 7, Search ranges: [(0, 7)]
trace:         Seeded fuzzy search incumbent score -1.000 from 0 candidate(s)
trace:         score_window: window_len=5, match_len=3, line_score=0.000, ratio_lines=0.000, final_score=0.133
trace:         score_window: window_len=5, match_len=3, line_score=0.000, ratio_lines=0.000, final_score=0.223
trace:         score_window: window_len=6, match_len=3, line_score=0.000, ratio_lines=0.000, final_score=0.213
trace:         score_window: window_len=6, match_len=3, line_score=0.000, ratio_lines=0.000, final_score=0.213
trace:         score_window: window_len=7, match_len=3, line_score=0.000, ratio_lines=0.000, final_score=0.204
trace:         score_window: window_len=5, match_len=3, line_score=0.000, ratio_lines=0.000, final_score=0.223
debug:       compute_scored_windows (parallel) complete: scored 28 window(s). Best candidate score=0.692 at line 4 (len=4).
trace:       Top fuzzy match candidates:
trace:         - Index 3, Len 4: Score 0.692 (Ratio 0.692) | Content: ["DEST_MODULE_LOCATION[0]=\"/kernel/drivers/video\"", "MAKE[0]=\"make module KERNEL_UNAME=${kernelver}\"", "CLEAN=\"make clean\"", "AUTOINSTALL=\"yes\""]
trace:         - Index 1, Len 4: Score 0.683 (Ratio 0.683) | Content: ["PACKAGE_VERSION=\"340.108\"", "BUILT_MODULE_NAME[0]=\"$PACKAGE_NAME\"", "DEST_MODULE_LOCATION[0]=\"/kernel/drivers/video\"", "MAKE[0]=\"make module KERNEL_UNAME=${kernelver}\""]
trace:         - Index 2, Len 4: Score 0.661 (Ratio 0.661) | Content: ["BUILT_MODULE_NAME[0]=\"$PACKAGE_NAME\"", "DEST_MODULE_LOCATION[0]=\"/kernel/drivers/video\"", "MAKE[0]=\"make module KERNEL_UNAME=${kernelver}\"", "CLEAN=\"make clean\""]
trace:         - Index 0, Len 4: Score 0.613 (Ratio 0.613) | Content: ["PACKAGE_NAME=\"nvidia\"", "PACKAGE_VERSION=\"340.108\"", "BUILT_MODULE_NAME[0]=\"$PACKAGE_NAME\"", "DEST_MODULE_LOCATION[0]=\"/kernel/drivers/video\""]
trace:         - Index 2, Len 3: Score 0.610 (Ratio 0.610) | Content: ["BUILT_MODULE_NAME[0]=\"$PACKAGE_NAME\"", "DEST_MODULE_LOCATION[0]=\"/kernel/drivers/video\"", "MAKE[0]=\"make module KERNEL_UNAME=${kernelver}\""]
trace:         New best score: 0.445 (ratio 0.445 [l:0.000,w:0.000]) at index 0 (window len 3)
trace:         New best score: 0.613 (ratio 0.613 [l:0.000,w:0.000]) at index 0 (window len 4)
trace:         New best score: 0.683 (ratio 0.683 [l:0.000,w:0.000]) at index 1 (window len 4)
trace:         New best score: 0.692 (ratio 0.692 [l:0.000,w:0.000]) at index 3 (window len 4)
debug:     Strategy 3 (Fuzzy): 0 window(s) met threshold 0.70
trace:       Top 3 passing candidates: []
warning:     Fuzzy match failed: best score was below threshold
debug:     Fuzzy match failed: Best location (index 3, len 4) had similarity 0.692, which is below the threshold of 0.700.
warning:   Hunk location search failed: Best fuzzy match at line 4 (score: 0.692) was below threshold (0.700)
debug:   HunkApplier: hunk 1 application outcome: Failed(FuzzyMatchBelowThreshold { best_score: 0.6919946808510639, threshold: 0.7, location: HunkLocation { start_index: 3, length: 4 } })
  Applying Hunk 1/1...
warning:   Failed to apply Hunk 1. Best fuzzy match at line 4 (score: 0.692) was below threshold (0.700)
debug: HunkApplier::into_content: assembling final content from 7 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 218 bytes (7 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'dkms.conf' (1 hunks, clean=false)
trace:   Generating diff for dry run...
debug:   [6/9] Applying patch for 'os-interface.c' (5 hunk(s))
Applying patch to: os-interface.c
debug:   apply_patch_to_file: target_dir='.', hunks=5, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'os-interface.c'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("os-interface.c")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'os-interface.c' safely resolves to '<TARGET_DIR>/os-interface.c'
debug:   Resolved safe target path: '<TARGET_DIR>/os-interface.c'
debug:   Target file exists: '<TARGET_DIR>/os-interface.c'. Reading content...
trace:     Read 29613 bytes (1320 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'os-interface.c' (5 hunks), original content: 29613 bytes
debug:   apply_patch_to_lines called with 1320 lines of original content.
debug: resolve_hunk_line_hints: evaluating 5 hunk(s) across 1320 target lines
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Hunk 1: already has explicit line hint 9
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Hunk 2: already has explicit line hint 664
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Hunk 3: already has explicit line hint 1018
trace: Hunk::get_match_block: extracted 16 match line(s)
trace:   Hunk 4: already has explicit line hint 1029
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Hunk 5: already has explicit line hint 1052
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 5/5 hunk(s) have anchors.
debug: HunkApplier: initialized with 5 hunk(s) across 1320 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 13 line(s) against target with 1320 line(s)
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Match block: [" */", "", "#define  __NO_VERSION__", "#include \"nv-misc.h\"", "", "#include \"os-interface.h\""]
trace: Hunk::get_replace_block: extracted 13 replacement line(s)
trace:   Replace block: [" */", "", "#define  __NO_VERSION__", "#include <linux/atomic.h>", "#include <linux/errno.h>", "#include <linux/spinlock.h>", "#include <linux/version.h>", "#include <linux/wait.h>", "#include <linux/workqueue.h>", "", "#include \"nv-misc.h\"", "", "#include \"os-interface.h\""]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 6 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=6, required_match_span=1, target lines=1320
trace:   find_hunk_location_internal: match_block has 6 lines (entropy=true), target has 1320 lines
trace:   find_hunk_location_internal called for a hunk with 6 lines to match against 1320 target lines.
trace:     Attempting exact match for hunk (match block has 6 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(9), entropy=true
trace:       Found 1 exact match candidate at index: 8
trace:     tie_break: Only one match found for 'exact' match at index 8. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 8.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 8, length: 6 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 8, length: 6 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 9 (length 6), match_type=Exact, total target lines=1320.
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:     Match block lines: 6 | Total hunk lines: 13
trace:     Target slice to replace: [" */", "", "#define  __NO_VERSION__", "#include \"nv-misc.h\"", "", "#include \"os-interface.h\""]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 13 line(s) to replace 6 line(s).
trace:     Replacement block content: [" */", "", "#define  __NO_VERSION__", "#include <linux/atomic.h>", "#include <linux/errno.h>", "#include <linux/spinlock.h>", "#include <linux/version.h>", "#include <linux/wait.h>", "#include <linux/workqueue.h>", "", "#include \"nv-misc.h\"", "", "#include \"os-interface.h\""]
trace:   Splicing final replacement block into target lines: range [8..14], replacement line count=13
  try_apply_hunk_at_location: successfully spliced hunk at line 9 (replaced 6 line(s), resulting target lines=1327)
trace:     Replaced lines: [" */", "", "#define  __NO_VERSION__", "#include \"nv-misc.h\"", "", "#include \"os-interface.h\""]
debug:   Candidate 1/1 at HunkLocation { start_index: 8, length: 6 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 8, length: 6 }, match_type: Exact, replaced_lines: [" */", "", "#define  __NO_VERSION__", "#include \"nv-misc.h\"", "", "#include \"os-interface.h\""] }
trace:   HunkApplier: hunk 1 applied at line 9 (len=6), delta=7, target lines now=1327
  Applying Hunk 1/5...
debug:     Successfully applied Hunk 1 at line 9 via Exact
trace:     Replaced lines:
trace:       -  */
trace:       - 
trace:       - #define  __NO_VERSION__
trace:       - #include "nv-misc.h"
trace:       - 
trace:       - #include "os-interface.h"
trace:   HunkApplier: shifting hunk 2 line hint from 664 to 671 (cumulative delta=7)
debug: apply_hunk_to_lines: applying hunk with 9 line(s) against target with 1327 line(s)
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Match block: ["", "", "", "#define MAX_ERROR_STRING 512"]
trace: Hunk::get_replace_block: extracted 9 replacement line(s)
trace:   Replace block: ["", "", "", "static DEFINE_SPINLOCK(nv_workqueue_state_lock);", "static DECLARE_WAIT_QUEUE_HEAD(nv_workqueue_wait_queue);", "static atomic_t nv_workqueue_pending = ATOMIC_INIT(0);", "static NvBool nv_workqueue_accepting = NV_FALSE;", "", "#define MAX_ERROR_STRING 512"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 4 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=4, required_match_span=1, target lines=1327
trace:   find_hunk_location_internal: match_block has 4 lines (entropy=true), target has 1327 lines
trace:   find_hunk_location_internal called for a hunk with 4 lines to match against 1327 target lines.
trace:     Attempting exact match for hunk (match block has 4 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(671), entropy=true
trace:       Found 1 exact match candidate at index: 670
trace:     tie_break: Only one match found for 'exact' match at index 670. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 670.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 670, length: 4 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 670, length: 4 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 671 (length 4), match_type=Exact, total target lines=1327.
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:     Match block lines: 4 | Total hunk lines: 9
trace:     Target slice to replace: ["", "", "", "#define MAX_ERROR_STRING 512"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 9 line(s) to replace 4 line(s).
trace:     Replacement block content: ["", "", "", "static DEFINE_SPINLOCK(nv_workqueue_state_lock);", "static DECLARE_WAIT_QUEUE_HEAD(nv_workqueue_wait_queue);", "static atomic_t nv_workqueue_pending = ATOMIC_INIT(0);", "static NvBool nv_workqueue_accepting = NV_FALSE;", "", "#define MAX_ERROR_STRING 512"]
trace:   Splicing final replacement block into target lines: range [670..674], replacement line count=9
  try_apply_hunk_at_location: successfully spliced hunk at line 671 (replaced 4 line(s), resulting target lines=1332)
trace:     Replaced lines: ["", "", "", "#define MAX_ERROR_STRING 512"]
debug:   Candidate 1/1 at HunkLocation { start_index: 670, length: 4 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 2 application outcome: Applied { location: HunkLocation { start_index: 670, length: 4 }, match_type: Exact, replaced_lines: ["", "", "", "#define MAX_ERROR_STRING 512"] }
trace:   HunkApplier: hunk 2 applied at line 671 (len=4), delta=5, target lines now=1332
  Applying Hunk 2/5...
debug:     Successfully applied Hunk 2 at line 671 via Exact
trace:     Replaced lines:
trace:       - 
trace:       - 
trace:       - 
trace:       - #define MAX_ERROR_STRING 512
trace:   HunkApplier: shifting hunk 3 line hint from 1018 to 1030 (cumulative delta=12)
debug: apply_hunk_to_lines: applying hunk with 104 line(s) against target with 1332 line(s)
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Match block: ["    }", "}", "", "static void os_execute_work_item(", "    NV_TASKQUEUE_DATA_T *data", ")"]
trace: Hunk::get_replace_block: extracted 104 replacement line(s)
trace:   Replace block: ["    }", "}", "", "/*", " * Keep NVIDIA work on a private queue. Flushing a system-wide workqueue can", " * wait for unrelated kernel work and can introduce lock-ordering problems.", " */", "static void nv_workqueue_flush_private_queue(void)", "{", "    nvidia_340xx_wq_flush();", "}", "", "int NV_API_CALL nv_workqueue_init(void)", "{", "    unsigned long flags;", "    int status = 0;", "", "    spin_lock_irqsave(&nv_workqueue_state_lock, flags);", "", "    if (nv_workqueue_accepting ||", "        atomic_read(&nv_workqueue_pending) != 0)", "    {", "        status = -EBUSY;", "    }", "    else", "    {", "        nv_workqueue_accepting = NV_TRUE;", "    }", "", "    spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "", "    return status;", "}", "", "void NV_API_CALL nv_workqueue_shutdown(void)", "{", "    unsigned long flags;", "", "    for (;;)", "    {", "        wait_event(nv_workqueue_wait_queue,", "                   atomic_read(&nv_workqueue_pending) == 0);", "", "        spin_lock_irqsave(&nv_workqueue_state_lock, flags);", "", "        if (atomic_read(&nv_workqueue_pending) == 0)", "        {", "            nv_workqueue_accepting = NV_FALSE;", "            spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "            break;", "        }", "", "        spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "    }", "", "    nv_workqueue_flush_private_queue();", "}", "", "int NV_API_CALL nv_workqueue_schedule(nv_task_t *work)", "{", "    unsigned long flags;", "    int queued;", "    int wake = 0;", "", "    spin_lock_irqsave(&nv_workqueue_state_lock, flags);", "", "    if (!nv_workqueue_accepting)", "    {", "        spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "        return 0;", "    }", "", "    atomic_inc(&nv_workqueue_pending);", "", "    /* Queue before releasing the lock so shutdown cannot miss this item. */", "    queued = nvidia_340xx_wq_queue(work);", "    if (!queued)", "        wake = atomic_dec_and_test(&nv_workqueue_pending);", "", "    spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "", "    if (wake)", "        wake_up(&nv_workqueue_wait_queue);", "", "    return queued;", "}", "", "void NV_API_CALL nv_workqueue_complete(void)", "{", "    if (atomic_dec_and_test(&nv_workqueue_pending))", "        wake_up(&nv_workqueue_wait_queue);", "}", "", "void NV_API_CALL nv_workqueue_flush(void)", "{", "    wait_event(nv_workqueue_wait_queue,", "               atomic_read(&nv_workqueue_pending) == 0);", "", "    nv_workqueue_flush_private_queue();", "}", "", "static void os_execute_work_item(", "    NV_TASKQUEUE_DATA_T *data", ")"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 6 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=6, required_match_span=1, target lines=1332
trace:   find_hunk_location_internal: match_block has 6 lines (entropy=true), target has 1332 lines
trace:   find_hunk_location_internal called for a hunk with 6 lines to match against 1332 target lines.
trace:     Attempting exact match for hunk (match block has 6 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1030), entropy=true
trace:       Found 1 exact match candidate at index: 1029
trace:     tie_break: Only one match found for 'exact' match at index 1029. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1029.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1029, length: 6 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1029, length: 6 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1030 (length 6), match_type=Exact, total target lines=1332.
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:     Match block lines: 6 | Total hunk lines: 104
trace:     Target slice to replace: ["    }", "}", "", "static void os_execute_work_item(", "    NV_TASKQUEUE_DATA_T *data", ")"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 104 line(s) to replace 6 line(s).
trace:     Replacement block content: ["    }", "}", "", "/*", " * Keep NVIDIA work on a private queue. Flushing a system-wide workqueue can", " * wait for unrelated kernel work and can introduce lock-ordering problems.", " */", "static void nv_workqueue_flush_private_queue(void)", "{", "    nvidia_340xx_wq_flush();", "}", "", "int NV_API_CALL nv_workqueue_init(void)", "{", "    unsigned long flags;", "    int status = 0;", "", "    spin_lock_irqsave(&nv_workqueue_state_lock, flags);", "", "    if (nv_workqueue_accepting ||", "        atomic_read(&nv_workqueue_pending) != 0)", "    {", "        status = -EBUSY;", "    }", "    else", "    {", "        nv_workqueue_accepting = NV_TRUE;", "    }", "", "    spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "", "    return status;", "}", "", "void NV_API_CALL nv_workqueue_shutdown(void)", "{", "    unsigned long flags;", "", "    for (;;)", "    {", "        wait_event(nv_workqueue_wait_queue,", "                   atomic_read(&nv_workqueue_pending) == 0);", "", "        spin_lock_irqsave(&nv_workqueue_state_lock, flags);", "", "        if (atomic_read(&nv_workqueue_pending) == 0)", "        {", "            nv_workqueue_accepting = NV_FALSE;", "            spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "            break;", "        }", "", "        spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "    }", "", "    nv_workqueue_flush_private_queue();", "}", "", "int NV_API_CALL nv_workqueue_schedule(nv_task_t *work)", "{", "    unsigned long flags;", "    int queued;", "    int wake = 0;", "", "    spin_lock_irqsave(&nv_workqueue_state_lock, flags);", "", "    if (!nv_workqueue_accepting)", "    {", "        spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "        return 0;", "    }", "", "    atomic_inc(&nv_workqueue_pending);", "", "    /* Queue before releasing the lock so shutdown cannot miss this item. */", "    queued = nvidia_340xx_wq_queue(work);", "    if (!queued)", "        wake = atomic_dec_and_test(&nv_workqueue_pending);", "", "    spin_unlock_irqrestore(&nv_workqueue_state_lock, flags);", "", "    if (wake)", "        wake_up(&nv_workqueue_wait_queue);", "", "    return queued;", "}", "", "void NV_API_CALL nv_workqueue_complete(void)", "{", "    if (atomic_dec_and_test(&nv_workqueue_pending))", "        wake_up(&nv_workqueue_wait_queue);", "}", "", "void NV_API_CALL nv_workqueue_flush(void)", "{", "    wait_event(nv_workqueue_wait_queue,", "               atomic_read(&nv_workqueue_pending) == 0);", "", "    nv_workqueue_flush_private_queue();", "}", "", "static void os_execute_work_item(", "    NV_TASKQUEUE_DATA_T *data", ")"]
trace:   Splicing final replacement block into target lines: range [1029..1035], replacement line count=104
  try_apply_hunk_at_location: successfully spliced hunk at line 1030 (replaced 6 line(s), resulting target lines=1430)
trace:     Replaced lines: ["    }", "}", "", "static void os_execute_work_item(", "    NV_TASKQUEUE_DATA_T *data", ")"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1029, length: 6 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 3 application outcome: Applied { location: HunkLocation { start_index: 1029, length: 6 }, match_type: Exact, replaced_lines: ["    }", "}", "", "static void os_execute_work_item(", "    NV_TASKQUEUE_DATA_T *data", ")"] }
trace:   HunkApplier: hunk 3 applied at line 1030 (len=6), delta=98, target lines now=1430
  Applying Hunk 3/5...
debug:     Successfully applied Hunk 3 at line 1030 via Exact
trace:     Replaced lines:
trace:       -     }
trace:       - }
trace:       - 
trace:       - static void os_execute_work_item(
trace:       -     NV_TASKQUEUE_DATA_T *data
trace:       - )
trace:   HunkApplier: shifting hunk 4 line hint from 1029 to 1139 (cumulative delta=110)
debug: apply_hunk_to_lines: applying hunk with 25 line(s) against target with 1430 line(s)
trace: Hunk::get_match_block: extracted 16 match line(s)
trace:   Match block: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_stack_t *sp = NULL;", "", "    NV_KMEM_CACHE_ALLOC_STACK(sp);", "    if (sp == NULL)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVRM: failed to allocate stack!\\n\");", "        return;", "    }", "", "    rm_execute_work_item(sp, work->data);", "", "    os_free_mem((void *)work);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);", "}"]
trace: Hunk::get_replace_block: extracted 17 replacement line(s)
trace:   Replace block: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_stack_t *sp = NULL;", "", "    NV_KMEM_CACHE_ALLOC_STACK(sp);", "    if (sp != NULL)", "    {", "        rm_execute_work_item(sp, work->data);", "        NV_KMEM_CACHE_FREE_STACK(sp);", "    }", "    else", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVRM: failed to allocate stack!\\n\");", "    }", "", "    os_free_mem((void *)work);", "    nv_workqueue_complete();", "}"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 16 match line(s)
trace: Hunk::required_match_span: calculated required match span as 12 line(s) (first_match_idx=Some(3), last_match_idx=Some(14))
trace: DefaultHunkFinder::find_candidate_locations: match block len=16, required_match_span=12, target lines=1430
trace:   find_hunk_location_internal: match_block has 16 lines (entropy=true), target has 1430 lines
trace:   find_hunk_location_internal called for a hunk with 16 lines to match against 1430 target lines.
trace:     Attempting exact match for hunk (match block has 16 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1139), entropy=true
trace:       Found 1 exact match candidate at index: 1134
trace:     tie_break: Only one match found for 'exact' match at index 1134. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1134.
trace:   Pruned candidates by min_span 12: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1134, length: 16 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1134, length: 16 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1135 (length 16), match_type=Exact, total target lines=1430.
trace: Hunk::get_match_block: extracted 16 match line(s)
trace:     Match block lines: 16 | Total hunk lines: 25
trace:     Target slice to replace: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_stack_t *sp = NULL;", "", "    NV_KMEM_CACHE_ALLOC_STACK(sp);", "    if (sp == NULL)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVRM: failed to allocate stack!\\n\");", "        return;", "    }", "", "    rm_execute_work_item(sp, work->data);", "", "    os_free_mem((void *)work);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);", "}"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 17 line(s) to replace 16 line(s).
trace:     Replacement block content: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_stack_t *sp = NULL;", "", "    NV_KMEM_CACHE_ALLOC_STACK(sp);", "    if (sp != NULL)", "    {", "        rm_execute_work_item(sp, work->data);", "        NV_KMEM_CACHE_FREE_STACK(sp);", "    }", "    else", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVRM: failed to allocate stack!\\n\");", "    }", "", "    os_free_mem((void *)work);", "    nv_workqueue_complete();", "}"]
trace:   Splicing final replacement block into target lines: range [1134..1150], replacement line count=17
  try_apply_hunk_at_location: successfully spliced hunk at line 1135 (replaced 16 line(s), resulting target lines=1431)
trace:     Replaced lines: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_stack_t *sp = NULL;", "", "    NV_KMEM_CACHE_ALLOC_STACK(sp);", "    if (sp == NULL)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVRM: failed to allocate stack!\\n\");", "        return;", "    }", "", "    rm_execute_work_item(sp, work->data);", "", "    os_free_mem((void *)work);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);", "}"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1134, length: 16 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 4 application outcome: Applied { location: HunkLocation { start_index: 1134, length: 16 }, match_type: Exact, replaced_lines: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_stack_t *sp = NULL;", "", "    NV_KMEM_CACHE_ALLOC_STACK(sp);", "    if (sp == NULL)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVRM: failed to allocate stack!\\n\");", "        return;", "    }", "", "    rm_execute_work_item(sp, work->data);", "", "    os_free_mem((void *)work);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);", "}"] }
trace:   HunkApplier: hunk 4 applied at line 1135 (len=16), delta=1, target lines now=1431
  Applying Hunk 4/5...
debug:     Successfully applied Hunk 4 at line 1135 via Exact
trace:     Replaced lines:
trace:       -     nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);
trace:       -     nv_stack_t *sp = NULL;
trace:       - 
trace:       -     NV_KMEM_CACHE_ALLOC_STACK(sp);
trace:       -     if (sp == NULL)
trace:       -     {
trace:       -         nv_printf(NV_DBG_ERRORS, "NVRM: failed to allocate stack!\n");
trace:       -         return;
trace:       -     }
trace:       - 
trace:       -     rm_execute_work_item(sp, work->data);
trace:       - 
trace:       -     os_free_mem((void *)work);
trace:       - 
trace:       -     NV_KMEM_CACHE_FREE_STACK(sp);
trace:       - }
trace:   HunkApplier: shifting hunk 5 line hint from 1052 to 1163 (cumulative delta=111)
debug: apply_hunk_to_lines: applying hunk with 12 line(s) against target with 1431 line(s)
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Match block: ["    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,", "                      (void *)work);", "    NV_TASKQUEUE_SCHEDULE(&work->task);", "", "    return RM_OK;", "}"]
trace: Hunk::get_replace_block: extracted 11 replacement line(s)
trace:   Replace block: ["    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,", "                      (void *)work);", "", "    if (!NV_TASKQUEUE_SCHEDULE(&work->task))", "    {", "        os_free_mem((void *)work);", "        return RM_ERR_NOT_READY;", "    }", "", "    return RM_OK;", "}"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 6 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=6, required_match_span=1, target lines=1431
trace:   find_hunk_location_internal: match_block has 6 lines (entropy=true), target has 1431 lines
trace:   find_hunk_location_internal called for a hunk with 6 lines to match against 1431 target lines.
trace:     Attempting exact match for hunk (match block has 6 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1163), entropy=true
trace:       Found 1 exact match candidate at index: 1166
trace:     tie_break: Only one match found for 'exact' match at index 1166. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1166.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1166, length: 6 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1166, length: 6 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1167 (length 6), match_type=Exact, total target lines=1431.
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:     Match block lines: 6 | Total hunk lines: 12
trace:     Target slice to replace: ["    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,", "                      (void *)work);", "    NV_TASKQUEUE_SCHEDULE(&work->task);", "", "    return RM_OK;", "}"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 11 line(s) to replace 6 line(s).
trace:     Replacement block content: ["    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,", "                      (void *)work);", "", "    if (!NV_TASKQUEUE_SCHEDULE(&work->task))", "    {", "        os_free_mem((void *)work);", "        return RM_ERR_NOT_READY;", "    }", "", "    return RM_OK;", "}"]
trace:   Splicing final replacement block into target lines: range [1166..1172], replacement line count=11
  try_apply_hunk_at_location: successfully spliced hunk at line 1167 (replaced 6 line(s), resulting target lines=1436)
trace:     Replaced lines: ["    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,", "                      (void *)work);", "    NV_TASKQUEUE_SCHEDULE(&work->task);", "", "    return RM_OK;", "}"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1166, length: 6 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 5 application outcome: Applied { location: HunkLocation { start_index: 1166, length: 6 }, match_type: Exact, replaced_lines: ["    NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,", "                      (void *)work);", "    NV_TASKQUEUE_SCHEDULE(&work->task);", "", "    return RM_OK;", "}"] }
trace:   HunkApplier: hunk 5 applied at line 1167 (len=6), delta=5, target lines now=1436
  Applying Hunk 5/5...
debug:     Successfully applied Hunk 5 at line 1167 via Exact
trace:     Replaced lines:
trace:       -     NV_TASKQUEUE_INIT(&work->task, os_execute_work_item,
trace:       -                       (void *)work);
trace:       -     NV_TASKQUEUE_SCHEDULE(&work->task);
trace:       - 
trace:       -     return RM_OK;
trace:       - }
debug: HunkApplier::into_content: assembling final content from 1436 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 32362 bytes (1436 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'os-interface.c' (5 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [7/9] Applying patch for 'nv-workqueue.c' (1 hunk(s))
trace: Patch::is_creation for 'nv-workqueue.c': true (first hunk old_start_line=Some(0))
trace: Patch::is_creation for 'nv-workqueue.c': true (first hunk old_start_line=Some(0))
Applying patch to: nv-workqueue.c
debug:   apply_patch_to_file: target_dir='.', hunks=1, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'nv-workqueue.c'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("nv-workqueue.c")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'nv-workqueue.c' safely resolves to '<TARGET_DIR>/nv-workqueue.c'
debug:   Resolved safe target path: '<TARGET_DIR>/nv-workqueue.c'
trace: Patch::is_creation for 'nv-workqueue.c': true (first hunk old_start_line=Some(0))
debug:   Target file '<TARGET_DIR>/nv-workqueue.c' does not exist. Assuming file creation.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'nv-workqueue.c' (1 hunks), original content: 0 bytes
debug:   apply_patch_to_lines called with 0 lines of original content.
debug: HunkApplier: initialized with 1 hunk(s) across 0 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 63 line(s) against target with 0 line(s)
trace: Hunk::get_match_block: extracted 0 match line(s)
trace:   Match block: []
trace: Hunk::get_replace_block: extracted 63 replacement line(s)
trace:   Replace block: ["// SPDX-License-Identifier: GPL-2.0-only", "/*", " * Dedicated workqueue for the NVIDIA 340xx kernel module.", " *", " * This helper is GPL-licensed because workqueue allocation and destruction", " * are GPL-only kernel APIs. The proprietary nvidia.ko module uses only the", " * non-GPL exported queue and flush wrappers below.", " */", "", "#include <linux/errno.h>", "#include <linux/export.h>", "#include <linux/init.h>", "#include <linux/module.h>", "#include <linux/version.h>", "#include <linux/workqueue.h>", "", "static struct workqueue_struct *nvidia_340xx_wq;", "", "int nvidia_340xx_wq_queue(struct work_struct *work);", "void nvidia_340xx_wq_flush(void);", "", "int nvidia_340xx_wq_queue(struct work_struct *work)", "{", "    return queue_work(nvidia_340xx_wq, work);", "}", "EXPORT_SYMBOL(nvidia_340xx_wq_queue);", "", "void nvidia_340xx_wq_flush(void)", "{", "    __flush_workqueue(nvidia_340xx_wq);", "}", "EXPORT_SYMBOL(nvidia_340xx_wq_flush);", "", "static int __init nvidia_340xx_wq_module_init(void)", "{", "#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 18, 0)", "    nvidia_340xx_wq = alloc_workqueue(\"nvidia-340xx\", WQ_PERCPU, 0);", "#else", "    nvidia_340xx_wq = alloc_workqueue(\"nvidia-340xx\", 0, 0);", "#endif", "", "    if (nvidia_340xx_wq == NULL)", "        return -ENOMEM;", "", "    return 0;", "}", "", "static void __exit nvidia_340xx_wq_module_exit(void)", "{", "    if (nvidia_340xx_wq != NULL)", "    {", "        drain_workqueue(nvidia_340xx_wq);", "        destroy_workqueue(nvidia_340xx_wq);", "        nvidia_340xx_wq = NULL;", "    }", "}", "", "module_init(nvidia_340xx_wq_module_init);", "module_exit(nvidia_340xx_wq_module_exit);", "", "MODULE_DESCRIPTION(\"Dedicated workqueue for NVIDIA 340xx\");", "MODULE_LICENSE(\"GPL\");", ""]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 0 match line(s)
trace: DefaultHunkFinder::find_candidate_locations: match block len=0, required_match_span=0, target lines=0
trace:   find_hunk_location_internal: match_block has 0 lines (entropy=false), target has 0 lines
trace:   find_hunk_location_internal called for a hunk with 0 lines to match against 0 target lines.
trace:     Match block is empty (pure addition).
debug:     Pure addition into empty target file: match at (0, 0).
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 0, length: 0 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 0, length: 0 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1 (length 0), match_type=Exact, total target lines=0.
trace: Hunk::get_match_block: extracted 0 match line(s)
trace:     Match block lines: 0 | Total hunk lines: 63
trace:     Target slice to replace: []
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 63 line(s) to replace 0 line(s).
trace:     Replacement block content: ["// SPDX-License-Identifier: GPL-2.0-only", "/*", " * Dedicated workqueue for the NVIDIA 340xx kernel module.", " *", " * This helper is GPL-licensed because workqueue allocation and destruction", " * are GPL-only kernel APIs. The proprietary nvidia.ko module uses only the", " * non-GPL exported queue and flush wrappers below.", " */", "", "#include <linux/errno.h>", "#include <linux/export.h>", "#include <linux/init.h>", "#include <linux/module.h>", "#include <linux/version.h>", "#include <linux/workqueue.h>", "", "static struct workqueue_struct *nvidia_340xx_wq;", "", "int nvidia_340xx_wq_queue(struct work_struct *work);", "void nvidia_340xx_wq_flush(void);", "", "int nvidia_340xx_wq_queue(struct work_struct *work)", "{", "    return queue_work(nvidia_340xx_wq, work);", "}", "EXPORT_SYMBOL(nvidia_340xx_wq_queue);", "", "void nvidia_340xx_wq_flush(void)", "{", "    __flush_workqueue(nvidia_340xx_wq);", "}", "EXPORT_SYMBOL(nvidia_340xx_wq_flush);", "", "static int __init nvidia_340xx_wq_module_init(void)", "{", "#if LINUX_VERSION_CODE >= KERNEL_VERSION(6, 18, 0)", "    nvidia_340xx_wq = alloc_workqueue(\"nvidia-340xx\", WQ_PERCPU, 0);", "#else", "    nvidia_340xx_wq = alloc_workqueue(\"nvidia-340xx\", 0, 0);", "#endif", "", "    if (nvidia_340xx_wq == NULL)", "        return -ENOMEM;", "", "    return 0;", "}", "", "static void __exit nvidia_340xx_wq_module_exit(void)", "{", "    if (nvidia_340xx_wq != NULL)", "    {", "        drain_workqueue(nvidia_340xx_wq);", "        destroy_workqueue(nvidia_340xx_wq);", "        nvidia_340xx_wq = NULL;", "    }", "}", "", "module_init(nvidia_340xx_wq_module_init);", "module_exit(nvidia_340xx_wq_module_exit);", "", "MODULE_DESCRIPTION(\"Dedicated workqueue for NVIDIA 340xx\");", "MODULE_LICENSE(\"GPL\");", ""]
trace:   Splicing final replacement block into target lines: range [0..0], replacement line count=63
  try_apply_hunk_at_location: successfully spliced hunk at line 1 (replaced 0 line(s), resulting target lines=63)
trace:     Replaced lines: []
debug:   Candidate 1/1 at HunkLocation { start_index: 0, length: 0 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 0, length: 0 }, match_type: Exact, replaced_lines: [] }
trace:   HunkApplier: hunk 1 applied at line 1 (len=0), delta=63, target lines now=63
trace:   HunkApplier: hunk touched EOF (start=0, inserted=63, total=63, eof_newline=true)
  Applying Hunk 1/1...
debug:     Successfully applied Hunk 1 at line 1 via Exact
trace:     Replaced lines:
debug: HunkApplier::into_content: assembling final content from 63 line(s) (eof_newline=Some(true), patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 1582 bytes (63 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'nv-workqueue.c' (1 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [8/9] Applying patch for 'nv-gvi.c' (4 hunk(s))
Applying patch to: nv-gvi.c
debug:   apply_patch_to_file: target_dir='.', hunks=4, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'nv-gvi.c'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("nv-gvi.c")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'nv-gvi.c' safely resolves to '<TARGET_DIR>/nv-gvi.c'
debug:   Resolved safe target path: '<TARGET_DIR>/nv-gvi.c'
debug:   Target file exists: '<TARGET_DIR>/nv-gvi.c'. Reading content...
trace:     Read 3240 bytes (141 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'nv-gvi.c' (4 hunks), original content: 3240 bytes
debug:   apply_patch_to_lines called with 141 lines of original content.
debug: resolve_hunk_line_hints: evaluating 4 hunk(s) across 141 target lines
trace: Hunk::get_match_block: extracted 7 match line(s)
trace:   Hunk 1: already has explicit line hint 29
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Hunk 2: already has explicit line hint 47
trace: Hunk::get_match_block: extracted 14 match line(s)
trace:   Hunk 3: already has explicit line hint 80
trace: Hunk::get_match_block: extracted 9 match line(s)
trace:   Hunk 4: already has explicit line hint 132
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 4/4 hunk(s) have anchors.
debug: HunkApplier: initialized with 4 hunk(s) across 141 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 9 line(s) against target with 141 line(s)
trace: Hunk::get_match_block: extracted 7 match line(s)
trace:   Match block: ["    BOOL ret = TRUE;", "", "    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);", "    if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))", "    {", "        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);", "    }"]
trace: Hunk::get_replace_block: extracted 8 replacement line(s)
trace:   Replace block: ["    BOOL ret = TRUE;", "", "    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);", "    if (need_to_run_bottom_half &&", "        !(nv->flags & (NV_FLAG_GVI_IN_SUSPEND | NV_FLAG_GVI_STOPPING)))", "    {", "        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);", "    }"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 7 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(3), last_match_idx=Some(3))
trace: DefaultHunkFinder::find_candidate_locations: match block len=7, required_match_span=1, target lines=141
trace:   find_hunk_location_internal: match_block has 7 lines (entropy=true), target has 141 lines
trace:   find_hunk_location_internal called for a hunk with 7 lines to match against 141 target lines.
trace:     Attempting exact match for hunk (match block has 7 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(29), entropy=true
trace:       Found 1 exact match candidate at index: 29
trace:     tie_break: Only one match found for 'exact' match at index 29. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 29.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 29, length: 7 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 29, length: 7 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 30 (length 7), match_type=Exact, total target lines=141.
trace: Hunk::get_match_block: extracted 7 match line(s)
trace:     Match block lines: 7 | Total hunk lines: 9
trace:     Target slice to replace: ["    BOOL ret = TRUE;", "", "    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);", "    if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))", "    {", "        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);", "    }"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 8 line(s) to replace 7 line(s).
trace:     Replacement block content: ["    BOOL ret = TRUE;", "", "    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);", "    if (need_to_run_bottom_half &&", "        !(nv->flags & (NV_FLAG_GVI_IN_SUSPEND | NV_FLAG_GVI_STOPPING)))", "    {", "        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);", "    }"]
trace:   Splicing final replacement block into target lines: range [29..36], replacement line count=8
  try_apply_hunk_at_location: successfully spliced hunk at line 30 (replaced 7 line(s), resulting target lines=142)
trace:     Replaced lines: ["    BOOL ret = TRUE;", "", "    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);", "    if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))", "    {", "        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);", "    }"]
debug:   Candidate 1/1 at HunkLocation { start_index: 29, length: 7 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 29, length: 7 }, match_type: Exact, replaced_lines: ["    BOOL ret = TRUE;", "", "    ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);", "    if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))", "    {", "        NV_TASKQUEUE_SCHEDULE(&nvl->work.task);", "    }"] }
trace:   HunkApplier: hunk 1 applied at line 30 (len=7), delta=1, target lines now=142
  Applying Hunk 1/4...
debug:     Successfully applied Hunk 1 at line 30 via Exact
trace:     Replaced lines:
trace:       -     BOOL ret = TRUE;
trace:       - 
trace:       -     ret = rm_gvi_isr(nvl->isr_sp, nv, &need_to_run_bottom_half);
trace:       -     if (need_to_run_bottom_half && !(nv->flags & NV_FLAG_GVI_IN_SUSPEND))
trace:       -     {
trace:       -         NV_TASKQUEUE_SCHEDULE(&nvl->work.task);
trace:       -     }
trace:   HunkApplier: shifting hunk 2 line hint from 47 to 48 (cumulative delta=1)
debug: apply_hunk_to_lines: applying hunk with 9 line(s) against target with 142 line(s)
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Match block: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;", "    nv  = NV_STATE_PTR(nvl);", "", "    rm_gvi_bh(nvl->isr_bh_sp, nv);", "}"]
trace: Hunk::get_replace_block: extracted 8 replacement line(s)
trace:   Replace block: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;", "    nv  = NV_STATE_PTR(nvl);", "", "    if (!(nv->flags & NV_FLAG_GVI_STOPPING))", "        rm_gvi_bh(nvl->isr_bh_sp, nv);", "    nv_workqueue_complete();", "}"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 6 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(4), last_match_idx=Some(4))
trace: DefaultHunkFinder::find_candidate_locations: match block len=6, required_match_span=1, target lines=142
trace:   find_hunk_location_internal: match_block has 6 lines (entropy=true), target has 142 lines
trace:   find_hunk_location_internal called for a hunk with 6 lines to match against 142 target lines.
trace:     Attempting exact match for hunk (match block has 6 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(48), entropy=true
trace:       Found 1 exact match candidate at index: 46
trace:     tie_break: Only one match found for 'exact' match at index 46. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 46.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 46, length: 6 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 46, length: 6 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 47 (length 6), match_type=Exact, total target lines=142.
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:     Match block lines: 6 | Total hunk lines: 9
trace:     Target slice to replace: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;", "    nv  = NV_STATE_PTR(nvl);", "", "    rm_gvi_bh(nvl->isr_bh_sp, nv);", "}"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 8 line(s) to replace 6 line(s).
trace:     Replacement block content: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;", "    nv  = NV_STATE_PTR(nvl);", "", "    if (!(nv->flags & NV_FLAG_GVI_STOPPING))", "        rm_gvi_bh(nvl->isr_bh_sp, nv);", "    nv_workqueue_complete();", "}"]
trace:   Splicing final replacement block into target lines: range [46..52], replacement line count=8
  try_apply_hunk_at_location: successfully spliced hunk at line 47 (replaced 6 line(s), resulting target lines=144)
trace:     Replaced lines: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;", "    nv  = NV_STATE_PTR(nvl);", "", "    rm_gvi_bh(nvl->isr_bh_sp, nv);", "}"]
debug:   Candidate 1/1 at HunkLocation { start_index: 46, length: 6 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 2 application outcome: Applied { location: HunkLocation { start_index: 46, length: 6 }, match_type: Exact, replaced_lines: ["    nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);", "    nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;", "    nv  = NV_STATE_PTR(nvl);", "", "    rm_gvi_bh(nvl->isr_bh_sp, nv);", "}"] }
trace:   HunkApplier: hunk 2 applied at line 47 (len=6), delta=2, target lines now=144
  Applying Hunk 2/4...
debug:     Successfully applied Hunk 2 at line 47 via Exact
trace:     Replaced lines:
trace:       -     nv_work_t *work = NV_TASKQUEUE_UNPACK_DATA(data);
trace:       -     nv_linux_state_t *nvl = (nv_linux_state_t *)work->data;
trace:       -     nv  = NV_STATE_PTR(nvl);
trace:       - 
trace:       -     rm_gvi_bh(nvl->isr_bh_sp, nv);
trace:       - }
trace:   HunkApplier: shifting hunk 3 line hint from 80 to 83 (cumulative delta=3)
debug: apply_hunk_to_lines: applying hunk with 23 line(s) against target with 144 line(s)
trace: Hunk::get_match_block: extracted 14 match line(s)
trace:   Match block: ["    nv = NV_STATE_PTR(lnv);", "", "    status = rm_shutdown_gvi_device(sp, nv);", "    if (status != 0)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVGVI: failed to stop gvi!\\n\");", "        goto failed;", "    }", "        ", "    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "", "    NV_TASKQUEUE_FLUSH();", "", "    status = rm_gvi_suspend(sp, nv);"]
trace: Hunk::get_replace_block: extracted 17 replacement line(s)
trace:   Replace block: ["    nv = NV_STATE_PTR(lnv);", "", "    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "", "    synchronize_irq(nv->interrupt_line);", "    NV_TASKQUEUE_FLUSH();", "", "    status = rm_shutdown_gvi_device(sp, nv);", "    if (status != 0)", "    {", "        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "        nv_printf(NV_DBG_ERRORS, \"NVGVI: failed to stop gvi!\\n\");", "        goto failed;", "    }", "    synchronize_irq(nv->interrupt_line);", "", "    status = rm_gvi_suspend(sp, nv);"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 14 match line(s)
trace: Hunk::required_match_span: calculated required match span as 11 line(s) (first_match_idx=Some(2), last_match_idx=Some(12))
trace: DefaultHunkFinder::find_candidate_locations: match block len=14, required_match_span=11, target lines=144
trace:   find_hunk_location_internal: match_block has 14 lines (entropy=true), target has 144 lines
trace:   find_hunk_location_internal called for a hunk with 14 lines to match against 144 target lines.
trace:     Attempting exact match for hunk (match block has 14 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(83), entropy=true
trace:       Found 1 exact match candidate at index: 83
trace:     tie_break: Only one match found for 'exact' match at index 83. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 83.
trace:   Pruned candidates by min_span 11: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 83, length: 14 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 83, length: 14 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 84 (length 14), match_type=Exact, total target lines=144.
trace: Hunk::get_match_block: extracted 14 match line(s)
trace:     Match block lines: 14 | Total hunk lines: 23
trace:     Target slice to replace: ["    nv = NV_STATE_PTR(lnv);", "", "    status = rm_shutdown_gvi_device(sp, nv);", "    if (status != 0)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVGVI: failed to stop gvi!\\n\");", "        goto failed;", "    }", "        ", "    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "", "    NV_TASKQUEUE_FLUSH();", "", "    status = rm_gvi_suspend(sp, nv);"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 17 line(s) to replace 14 line(s).
trace:     Replacement block content: ["    nv = NV_STATE_PTR(lnv);", "", "    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "", "    synchronize_irq(nv->interrupt_line);", "    NV_TASKQUEUE_FLUSH();", "", "    status = rm_shutdown_gvi_device(sp, nv);", "    if (status != 0)", "    {", "        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "        nv_printf(NV_DBG_ERRORS, \"NVGVI: failed to stop gvi!\\n\");", "        goto failed;", "    }", "    synchronize_irq(nv->interrupt_line);", "", "    status = rm_gvi_suspend(sp, nv);"]
trace:   Splicing final replacement block into target lines: range [83..97], replacement line count=17
  try_apply_hunk_at_location: successfully spliced hunk at line 84 (replaced 14 line(s), resulting target lines=147)
trace:     Replaced lines: ["    nv = NV_STATE_PTR(lnv);", "", "    status = rm_shutdown_gvi_device(sp, nv);", "    if (status != 0)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVGVI: failed to stop gvi!\\n\");", "        goto failed;", "    }", "        ", "    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "", "    NV_TASKQUEUE_FLUSH();", "", "    status = rm_gvi_suspend(sp, nv);"]
debug:   Candidate 1/1 at HunkLocation { start_index: 83, length: 14 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 3 application outcome: Applied { location: HunkLocation { start_index: 83, length: 14 }, match_type: Exact, replaced_lines: ["    nv = NV_STATE_PTR(lnv);", "", "    status = rm_shutdown_gvi_device(sp, nv);", "    if (status != 0)", "    {", "        nv_printf(NV_DBG_ERRORS, \"NVGVI: failed to stop gvi!\\n\");", "        goto failed;", "    }", "        ", "    nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "", "    NV_TASKQUEUE_FLUSH();", "", "    status = rm_gvi_suspend(sp, nv);"] }
trace:   HunkApplier: hunk 3 applied at line 84 (len=14), delta=3, target lines now=147
  Applying Hunk 3/4...
debug:     Successfully applied Hunk 3 at line 84 via Exact
trace:     Replaced lines:
trace:       -     nv = NV_STATE_PTR(lnv);
trace:       - 
trace:       -     status = rm_shutdown_gvi_device(sp, nv);
trace:       -     if (status != 0)
trace:       -     {
trace:       -         nv_printf(NV_DBG_ERRORS, "NVGVI: failed to stop gvi!\n");
trace:       -         goto failed;
trace:       -     }
trace:       -         
trace:       -     nv->flags |= NV_FLAG_GVI_IN_SUSPEND;
trace:       - 
trace:       -     NV_TASKQUEUE_FLUSH();
trace:       - 
trace:       -     status = rm_gvi_suspend(sp, nv);
trace:   HunkApplier: shifting hunk 4 line hint from 132 to 138 (cumulative delta=6)
debug: apply_hunk_to_lines: applying hunk with 13 line(s) against target with 147 line(s)
trace: Hunk::get_match_block: extracted 9 match line(s)
trace:   Match block: ["    }", "", "    nv = NV_STATE_PTR(lnv);", "    status = rm_gvi_resume(sp, nv);", "    if (status == RM_OK)", "        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "    NV_KMEM_CACHE_FREE_STACK(sp);", "    return status;", "}"]
trace: Hunk::get_replace_block: extracted 11 replacement line(s)
trace:   Replace block: ["    }", "", "    nv = NV_STATE_PTR(lnv);", "    /* rm_gvi_resume may re-enable GVI interrupts before it returns. */", "    nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "    status = rm_gvi_resume(sp, nv);", "    if (status != RM_OK)", "        nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "    NV_KMEM_CACHE_FREE_STACK(sp);", "    return status;", "}"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 9 match line(s)
trace: Hunk::required_match_span: calculated required match span as 4 line(s) (first_match_idx=Some(2), last_match_idx=Some(5))
trace: DefaultHunkFinder::find_candidate_locations: match block len=9, required_match_span=4, target lines=147
trace:   find_hunk_location_internal: match_block has 9 lines (entropy=true), target has 147 lines
trace:   find_hunk_location_internal called for a hunk with 9 lines to match against 147 target lines.
trace:     Attempting exact match for hunk (match block has 9 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(138), entropy=true
trace:       Found 1 exact match candidate at index: 136
trace:     tie_break: Only one match found for 'exact' match at index 136. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 136.
trace:   Pruned candidates by min_span 4: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 136, length: 9 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 136, length: 9 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 137 (length 9), match_type=Exact, total target lines=147.
trace: Hunk::get_match_block: extracted 9 match line(s)
trace:     Match block lines: 9 | Total hunk lines: 13
trace:     Target slice to replace: ["    }", "", "    nv = NV_STATE_PTR(lnv);", "    status = rm_gvi_resume(sp, nv);", "    if (status == RM_OK)", "        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "    NV_KMEM_CACHE_FREE_STACK(sp);", "    return status;", "}"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 11 line(s) to replace 9 line(s).
trace:     Replacement block content: ["    }", "", "    nv = NV_STATE_PTR(lnv);", "    /* rm_gvi_resume may re-enable GVI interrupts before it returns. */", "    nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "    status = rm_gvi_resume(sp, nv);", "    if (status != RM_OK)", "        nv->flags |= NV_FLAG_GVI_IN_SUSPEND;", "    NV_KMEM_CACHE_FREE_STACK(sp);", "    return status;", "}"]
trace:   Splicing final replacement block into target lines: range [136..145], replacement line count=11
  try_apply_hunk_at_location: successfully spliced hunk at line 137 (replaced 9 line(s), resulting target lines=149)
trace:     Replaced lines: ["    }", "", "    nv = NV_STATE_PTR(lnv);", "    status = rm_gvi_resume(sp, nv);", "    if (status == RM_OK)", "        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "    NV_KMEM_CACHE_FREE_STACK(sp);", "    return status;", "}"]
debug:   Candidate 1/1 at HunkLocation { start_index: 136, length: 9 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 4 application outcome: Applied { location: HunkLocation { start_index: 136, length: 9 }, match_type: Exact, replaced_lines: ["    }", "", "    nv = NV_STATE_PTR(lnv);", "    status = rm_gvi_resume(sp, nv);", "    if (status == RM_OK)", "        nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;", "    NV_KMEM_CACHE_FREE_STACK(sp);", "    return status;", "}"] }
trace:   HunkApplier: hunk 4 applied at line 137 (len=9), delta=2, target lines now=149
  Applying Hunk 4/4...
debug:     Successfully applied Hunk 4 at line 137 via Exact
trace:     Replaced lines:
trace:       -     }
trace:       - 
trace:       -     nv = NV_STATE_PTR(lnv);
trace:       -     status = rm_gvi_resume(sp, nv);
trace:       -     if (status == RM_OK)
trace:       -         nv->flags &= ~NV_FLAG_GVI_IN_SUSPEND;
trace:       -     NV_KMEM_CACHE_FREE_STACK(sp);
trace:       -     return status;
trace:       - }
debug: HunkApplier::into_content: assembling final content from 149 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 3584 bytes (149 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'nv-gvi.c' (4 hunks, clean=true)
trace:   Generating diff for dry run...
debug:   [9/9] Applying patch for 'nv.c' (7 hunk(s))
Applying patch to: nv.c
debug:   apply_patch_to_file: target_dir='.', hunks=7, dry_run=true, fuzz=0.70
trace:   Checking path safety for base '.' and relative path 'nv.c'
trace:   ensure_path_is_safe: canonicalized base directory '<TARGET_DIR>'
trace:   ensure_path_is_safe: processing component 'Normal("nv.c")' on virtual path '<TARGET_DIR>'
trace:   Path safety verified: 'nv.c' safely resolves to '<TARGET_DIR>/nv.c'
debug:   Resolved safe target path: '<TARGET_DIR>/nv.c'
debug:   Target file exists: '<TARGET_DIR>/nv.c'. Reading content...
trace:     Read 103697 bytes (3654 lines) from target file.
debug:   Applying patch logic to content in-memory...
debug: apply_patch_to_content: patch for 'nv.c' (7 hunks), original content: 103697 bytes
debug:   apply_patch_to_lines called with 3654 lines of original content.
debug: resolve_hunk_line_hints: evaluating 7 hunk(s) across 3654 target lines
trace: Hunk::get_match_block: extracted 7 match line(s)
trace:   Hunk 1: already has explicit line hint 772
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Hunk 2: already has explicit line hint 816
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Hunk 3: already has explicit line hint 1050
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Hunk 4: already has explicit line hint 1107
trace: Hunk::get_match_block: extracted 11 match line(s)
trace:   Hunk 5: already has explicit line hint 1407
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Hunk 6: already has explicit line hint 1567
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Hunk 7: already has explicit line hint 3010
trace: resolve_hunk_line_hints: beginning relaxation pass 1
debug: resolve_hunk_line_hints: completed hint resolution. 7/7 hunk(s) have anchors.
debug: HunkApplier: initialized with 7 hunk(s) across 3654 line(s) of target content (fuzz_factor=0.70, dry_run=true)
trace: HunkApplier::set_original_newline_status: original_ends_with_newline=true
debug: apply_hunk_to_lines: applying hunk with 18 line(s) against target with 3654 line(s)
trace: Hunk::get_match_block: extracted 7 match line(s)
trace:   Match block: ["        goto failed4;", "    }", "", "    if (!rm_init_rm(sp))", "    {", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);"]
trace: Hunk::get_replace_block: extracted 18 replacement line(s)
trace:   Replace block: ["        goto failed4;", "    }", "", "    rc = nv_workqueue_init();", "    if (rc != 0)", "    {", "        nv_printf(NV_DBG_ERRORS,", "                  \"NVRM: failed to initialize work tracking: %d\\n\", rc);", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);", "        goto failed4;", "    }", "", "    if (!rm_init_rm(sp))", "    {", "        nv_workqueue_shutdown();", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 7 match line(s)
trace: Hunk::required_match_span: calculated required match span as 3 line(s) (first_match_idx=Some(2), last_match_idx=Some(4))
trace: DefaultHunkFinder::find_candidate_locations: match block len=7, required_match_span=3, target lines=3654
trace:   find_hunk_location_internal: match_block has 7 lines (entropy=true), target has 3654 lines
trace:   find_hunk_location_internal called for a hunk with 7 lines to match against 3654 target lines.
trace:     Attempting exact match for hunk (match block has 7 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(772), entropy=true
trace:       Found 1 exact match candidate at index: 776
trace:     tie_break: Only one match found for 'exact' match at index 776. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 776.
trace:   Pruned candidates by min_span 3: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 776, length: 7 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 776, length: 7 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 777 (length 7), match_type=Exact, total target lines=3654.
trace: Hunk::get_match_block: extracted 7 match line(s)
trace:     Match block lines: 7 | Total hunk lines: 18
trace:     Target slice to replace: ["        goto failed4;", "    }", "", "    if (!rm_init_rm(sp))", "    {", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 18 line(s) to replace 7 line(s).
trace:     Replacement block content: ["        goto failed4;", "    }", "", "    rc = nv_workqueue_init();", "    if (rc != 0)", "    {", "        nv_printf(NV_DBG_ERRORS,", "                  \"NVRM: failed to initialize work tracking: %d\\n\", rc);", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);", "        goto failed4;", "    }", "", "    if (!rm_init_rm(sp))", "    {", "        nv_workqueue_shutdown();", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);"]
trace:   Splicing final replacement block into target lines: range [776..783], replacement line count=18
  try_apply_hunk_at_location: successfully spliced hunk at line 777 (replaced 7 line(s), resulting target lines=3665)
trace:     Replaced lines: ["        goto failed4;", "    }", "", "    if (!rm_init_rm(sp))", "    {", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);"]
debug:   Candidate 1/1 at HunkLocation { start_index: 776, length: 7 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 1 application outcome: Applied { location: HunkLocation { start_index: 776, length: 7 }, match_type: Exact, replaced_lines: ["        goto failed4;", "    }", "", "    if (!rm_init_rm(sp))", "    {", "        NV_KMEM_CACHE_FREE_STACK(sp);", "        NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);"] }
trace:   HunkApplier: hunk 1 applied at line 777 (len=7), delta=11, target lines now=3665
  Applying Hunk 1/7...
debug:     Successfully applied Hunk 1 at line 777 via Exact
trace:     Replaced lines:
trace:       -         goto failed4;
trace:       -     }
trace:       - 
trace:       -     if (!rm_init_rm(sp))
trace:       -     {
trace:       -         NV_KMEM_CACHE_FREE_STACK(sp);
trace:       -         NV_KMEM_CACHE_DESTROY(nv_stack_t_cache);
trace:   HunkApplier: shifting hunk 2 line hint from 816 to 827 (cumulative delta=11)
debug: apply_hunk_to_lines: applying hunk with 6 line(s) against target with 3665 line(s)
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Match block: ["    {", "        rc = -ENODEV;", "        nv_printf(NV_DBG_ERRORS, \"NVRM: No NVIDIA graphics adapter found!\\n\");", "        goto failed4;", "    }"]
trace: Hunk::get_replace_block: extracted 6 replacement line(s)
trace:   Replace block: ["    {", "        rc = -ENODEV;", "        nv_printf(NV_DBG_ERRORS, \"NVRM: No NVIDIA graphics adapter found!\\n\");", "        nv_workqueue_shutdown();", "        goto failed4;", "    }"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 5 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(2), last_match_idx=Some(2))
trace: DefaultHunkFinder::find_candidate_locations: match block len=5, required_match_span=1, target lines=3665
trace:   find_hunk_location_internal: match_block has 5 lines (entropy=true), target has 3665 lines
trace:   find_hunk_location_internal called for a hunk with 5 lines to match against 3665 target lines.
trace:     Attempting exact match for hunk (match block has 5 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(827), entropy=true
trace:       Found 1 exact match candidate at index: 833
trace:     tie_break: Only one match found for 'exact' match at index 833. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 833.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 833, length: 5 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 833, length: 5 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 834 (length 5), match_type=Exact, total target lines=3665.
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:     Match block lines: 5 | Total hunk lines: 6
trace:     Target slice to replace: ["    {", "        rc = -ENODEV;", "        nv_printf(NV_DBG_ERRORS, \"NVRM: No NVIDIA graphics adapter found!\\n\");", "        goto failed4;", "    }"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 6 line(s) to replace 5 line(s).
trace:     Replacement block content: ["    {", "        rc = -ENODEV;", "        nv_printf(NV_DBG_ERRORS, \"NVRM: No NVIDIA graphics adapter found!\\n\");", "        nv_workqueue_shutdown();", "        goto failed4;", "    }"]
trace:   Splicing final replacement block into target lines: range [833..838], replacement line count=6
  try_apply_hunk_at_location: successfully spliced hunk at line 834 (replaced 5 line(s), resulting target lines=3666)
trace:     Replaced lines: ["    {", "        rc = -ENODEV;", "        nv_printf(NV_DBG_ERRORS, \"NVRM: No NVIDIA graphics adapter found!\\n\");", "        goto failed4;", "    }"]
debug:   Candidate 1/1 at HunkLocation { start_index: 833, length: 5 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 2 application outcome: Applied { location: HunkLocation { start_index: 833, length: 5 }, match_type: Exact, replaced_lines: ["    {", "        rc = -ENODEV;", "        nv_printf(NV_DBG_ERRORS, \"NVRM: No NVIDIA graphics adapter found!\\n\");", "        goto failed4;", "    }"] }
trace:   HunkApplier: hunk 2 applied at line 834 (len=5), delta=1, target lines now=3666
  Applying Hunk 2/7...
debug:     Successfully applied Hunk 2 at line 834 via Exact
trace:     Replaced lines:
trace:       -     {
trace:       -         rc = -ENODEV;
trace:       -         nv_printf(NV_DBG_ERRORS, "NVRM: No NVIDIA graphics adapter found!\n");
trace:       -         goto failed4;
trace:       -     }
trace:   HunkApplier: shifting hunk 3 line hint from 1050 to 1062 (cumulative delta=12)
debug: apply_hunk_to_lines: applying hunk with 5 line(s) against target with 3666 line(s)
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Match block: ["failed5:", "    rm_shutdown_rm(sp);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);"]
trace: Hunk::get_replace_block: extracted 5 replacement line(s)
trace:   Replace block: ["failed5:", "    nv_workqueue_shutdown();", "    rm_shutdown_rm(sp);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 4 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(0), last_match_idx=Some(0))
trace: DefaultHunkFinder::find_candidate_locations: match block len=4, required_match_span=1, target lines=3666
trace:   find_hunk_location_internal: match_block has 4 lines (entropy=true), target has 3666 lines
trace:   find_hunk_location_internal called for a hunk with 4 lines to match against 3666 target lines.
trace:     Attempting exact match for hunk (match block has 4 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1062), entropy=true
trace:       Found 1 exact match candidate at index: 1062
trace:     tie_break: Only one match found for 'exact' match at index 1062. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1062.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1062, length: 4 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1062, length: 4 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1063 (length 4), match_type=Exact, total target lines=3666.
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:     Match block lines: 4 | Total hunk lines: 5
trace:     Target slice to replace: ["failed5:", "    rm_shutdown_rm(sp);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 5 line(s) to replace 4 line(s).
trace:     Replacement block content: ["failed5:", "    nv_workqueue_shutdown();", "    rm_shutdown_rm(sp);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);"]
trace:   Splicing final replacement block into target lines: range [1062..1066], replacement line count=5
  try_apply_hunk_at_location: successfully spliced hunk at line 1063 (replaced 4 line(s), resulting target lines=3667)
trace:     Replaced lines: ["failed5:", "    rm_shutdown_rm(sp);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1062, length: 4 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 3 application outcome: Applied { location: HunkLocation { start_index: 1062, length: 4 }, match_type: Exact, replaced_lines: ["failed5:", "    rm_shutdown_rm(sp);", "", "    NV_KMEM_CACHE_FREE_STACK(sp);"] }
trace:   HunkApplier: hunk 3 applied at line 1063 (len=4), delta=1, target lines now=3667
  Applying Hunk 3/7...
debug:     Successfully applied Hunk 3 at line 1063 via Exact
trace:     Replaced lines:
trace:       - failed5:
trace:       -     rm_shutdown_rm(sp);
trace:       - 
trace:       -     NV_KMEM_CACHE_FREE_STACK(sp);
trace:   HunkApplier: shifting hunk 4 line hint from 1107 to 1120 (cumulative delta=13)
debug: apply_hunk_to_lines: applying hunk with 5 line(s) against target with 3667 line(s)
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:   Match block: ["    // Shutdown the resource manager", "    rm_shutdown_rm(sp);", "", "#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \\"]
trace: Hunk::get_replace_block: extracted 5 replacement line(s)
trace:   Replace block: ["    // Shutdown the resource manager", "    nv_workqueue_shutdown();", "    rm_shutdown_rm(sp);", "", "#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \\"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 4 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(0), last_match_idx=Some(0))
trace: DefaultHunkFinder::find_candidate_locations: match block len=4, required_match_span=1, target lines=3667
trace:   find_hunk_location_internal: match_block has 4 lines (entropy=true), target has 3667 lines
trace:   find_hunk_location_internal called for a hunk with 4 lines to match against 3667 target lines.
trace:     Attempting exact match for hunk (match block has 4 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1120), entropy=true
trace:       Found 1 exact match candidate at index: 1120
trace:     tie_break: Only one match found for 'exact' match at index 1120. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1120.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1120, length: 4 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1120, length: 4 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1121 (length 4), match_type=Exact, total target lines=3667.
trace: Hunk::get_match_block: extracted 4 match line(s)
trace:     Match block lines: 4 | Total hunk lines: 5
trace:     Target slice to replace: ["    // Shutdown the resource manager", "    rm_shutdown_rm(sp);", "", "#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \\"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 5 line(s) to replace 4 line(s).
trace:     Replacement block content: ["    // Shutdown the resource manager", "    nv_workqueue_shutdown();", "    rm_shutdown_rm(sp);", "", "#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \\"]
trace:   Splicing final replacement block into target lines: range [1120..1124], replacement line count=5
  try_apply_hunk_at_location: successfully spliced hunk at line 1121 (replaced 4 line(s), resulting target lines=3668)
trace:     Replaced lines: ["    // Shutdown the resource manager", "    rm_shutdown_rm(sp);", "", "#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \\"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1120, length: 4 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 4 application outcome: Applied { location: HunkLocation { start_index: 1120, length: 4 }, match_type: Exact, replaced_lines: ["    // Shutdown the resource manager", "    rm_shutdown_rm(sp);", "", "#if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \\"] }
trace:   HunkApplier: hunk 4 applied at line 1121 (len=4), delta=1, target lines now=3668
  Applying Hunk 4/7...
debug:     Successfully applied Hunk 4 at line 1121 via Exact
trace:     Replaced lines:
trace:       -     // Shutdown the resource manager
trace:       -     rm_shutdown_rm(sp);
trace:       - 
trace:       - #if defined(NVCPU_X86_64) && defined(CONFIG_IA32_EMULATION) && \
trace:   HunkApplier: shifting hunk 5 line hint from 1407 to 1421 (cumulative delta=14)
debug: apply_hunk_to_lines: applying hunk with 15 line(s) against target with 3668 line(s)
trace: Hunk::get_match_block: extracted 11 match line(s)
trace:   Match block: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,", "                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);", "            if (rc == 0)", "            {", "                nvl->work.data = (void *)nvl;", "                NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,", "                                  (void *)&nvl->work);", "                rm_init_gvi_device(sp, nv);", "                goto done;"]
trace: Hunk::get_replace_block: extracted 12 replacement line(s)
trace:   Replace block: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            nvl->work.data = (void *)nvl;", "            NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,", "                              (void *)&nvl->work);", "            nv->flags &= ~NV_FLAG_GVI_STOPPING;", "            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,", "                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);", "            if (rc == 0)", "            {", "                rm_init_gvi_device(sp, nv);", "                goto done;"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 11 match line(s)
trace: Hunk::required_match_span: calculated required match span as 8 line(s) (first_match_idx=Some(1), last_match_idx=Some(8))
trace: DefaultHunkFinder::find_candidate_locations: match block len=11, required_match_span=8, target lines=3668
trace:   find_hunk_location_internal: match_block has 11 lines (entropy=true), target has 3668 lines
trace:   find_hunk_location_internal called for a hunk with 11 lines to match against 3668 target lines.
trace:     Attempting exact match for hunk (match block has 11 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1421), entropy=true
trace:       Found 1 exact match candidate at index: 1420
trace:     tie_break: Only one match found for 'exact' match at index 1420. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1420.
trace:   Pruned candidates by min_span 8: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1420, length: 11 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1420, length: 11 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1421 (length 11), match_type=Exact, total target lines=3668.
trace: Hunk::get_match_block: extracted 11 match line(s)
trace:     Match block lines: 11 | Total hunk lines: 15
trace:     Target slice to replace: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,", "                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);", "            if (rc == 0)", "            {", "                nvl->work.data = (void *)nvl;", "                NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,", "                                  (void *)&nvl->work);", "                rm_init_gvi_device(sp, nv);", "                goto done;"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 12 line(s) to replace 11 line(s).
trace:     Replacement block content: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            nvl->work.data = (void *)nvl;", "            NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,", "                              (void *)&nvl->work);", "            nv->flags &= ~NV_FLAG_GVI_STOPPING;", "            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,", "                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);", "            if (rc == 0)", "            {", "                rm_init_gvi_device(sp, nv);", "                goto done;"]
trace:   Splicing final replacement block into target lines: range [1420..1431], replacement line count=12
  try_apply_hunk_at_location: successfully spliced hunk at line 1421 (replaced 11 line(s), resulting target lines=3669)
trace:     Replaced lines: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,", "                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);", "            if (rc == 0)", "            {", "                nvl->work.data = (void *)nvl;", "                NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,", "                                  (void *)&nvl->work);", "                rm_init_gvi_device(sp, nv);", "                goto done;"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1420, length: 11 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 5 application outcome: Applied { location: HunkLocation { start_index: 1420, length: 11 }, match_type: Exact, replaced_lines: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,", "                             IRQF_SHARED, NV_DEV_NAME, (void *)nvl);", "            if (rc == 0)", "            {", "                nvl->work.data = (void *)nvl;", "                NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,", "                                  (void *)&nvl->work);", "                rm_init_gvi_device(sp, nv);", "                goto done;"] }
trace:   HunkApplier: hunk 5 applied at line 1421 (len=11), delta=1, target lines now=3669
  Applying Hunk 5/7...
debug:     Successfully applied Hunk 5 at line 1421 via Exact
trace:     Replaced lines:
trace:       -         if (NV_IS_GVI_DEVICE(nv))
trace:       -         {
trace:       -             rc = request_irq(nv->interrupt_line, nv_gvi_kern_isr,
trace:       -                              IRQF_SHARED, NV_DEV_NAME, (void *)nvl);
trace:       -             if (rc == 0)
trace:       -             {
trace:       -                 nvl->work.data = (void *)nvl;
trace:       -                 NV_TASKQUEUE_INIT(&nvl->work.task, nv_gvi_kern_bh,
trace:       -                                   (void *)&nvl->work);
trace:       -                 rm_init_gvi_device(sp, nv);
trace:       -                 goto done;
trace:   HunkApplier: shifting hunk 6 line hint from 1567 to 1582 (cumulative delta=15)
debug: apply_hunk_to_lines: applying hunk with 10 line(s) against target with 3669 line(s)
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:   Match block: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rm_shutdown_gvi_device(sp, nv);", "            NV_TASKQUEUE_FLUSH();", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }"]
trace: Hunk::get_replace_block: extracted 9 replacement line(s)
trace:   Replace block: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            nv->flags |= NV_FLAG_GVI_STOPPING;", "            synchronize_irq(nv->interrupt_line);", "            NV_TASKQUEUE_FLUSH();", "            rm_shutdown_gvi_device(sp, nv);", "            synchronize_irq(nv->interrupt_line);", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 6 match line(s)
trace: Hunk::required_match_span: calculated required match span as 2 line(s) (first_match_idx=Some(2), last_match_idx=Some(3))
trace: DefaultHunkFinder::find_candidate_locations: match block len=6, required_match_span=2, target lines=3669
trace:   find_hunk_location_internal: match_block has 6 lines (entropy=true), target has 3669 lines
trace:   find_hunk_location_internal called for a hunk with 6 lines to match against 3669 target lines.
trace:     Attempting exact match for hunk (match block has 6 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(1582), entropy=true
trace:       Found 1 exact match candidate at index: 1581
trace:     tie_break: Only one match found for 'exact' match at index 1581. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 1581.
trace:   Pruned candidates by min_span 2: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 1581, length: 6 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 1581, length: 6 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 1582 (length 6), match_type=Exact, total target lines=3669.
trace: Hunk::get_match_block: extracted 6 match line(s)
trace:     Match block lines: 6 | Total hunk lines: 10
trace:     Target slice to replace: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rm_shutdown_gvi_device(sp, nv);", "            NV_TASKQUEUE_FLUSH();", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 9 line(s) to replace 6 line(s).
trace:     Replacement block content: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            nv->flags |= NV_FLAG_GVI_STOPPING;", "            synchronize_irq(nv->interrupt_line);", "            NV_TASKQUEUE_FLUSH();", "            rm_shutdown_gvi_device(sp, nv);", "            synchronize_irq(nv->interrupt_line);", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }"]
trace:   Splicing final replacement block into target lines: range [1581..1587], replacement line count=9
  try_apply_hunk_at_location: successfully spliced hunk at line 1582 (replaced 6 line(s), resulting target lines=3672)
trace:     Replaced lines: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rm_shutdown_gvi_device(sp, nv);", "            NV_TASKQUEUE_FLUSH();", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }"]
debug:   Candidate 1/1 at HunkLocation { start_index: 1581, length: 6 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 6 application outcome: Applied { location: HunkLocation { start_index: 1581, length: 6 }, match_type: Exact, replaced_lines: ["        if (NV_IS_GVI_DEVICE(nv))", "        {", "            rm_shutdown_gvi_device(sp, nv);", "            NV_TASKQUEUE_FLUSH();", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }"] }
trace:   HunkApplier: hunk 6 applied at line 1582 (len=6), delta=3, target lines now=3672
  Applying Hunk 6/7...
debug:     Successfully applied Hunk 6 at line 1582 via Exact
trace:     Replaced lines:
trace:       -         if (NV_IS_GVI_DEVICE(nv))
trace:       -         {
trace:       -             rm_shutdown_gvi_device(sp, nv);
trace:       -             NV_TASKQUEUE_FLUSH();
trace:       -             free_irq(nv->interrupt_line, (void *)nvl);
trace:       -         }
trace:   HunkApplier: shifting hunk 7 line hint from 3010 to 3028 (cumulative delta=18)
debug: apply_hunk_to_lines: applying hunk with 18 line(s) against target with 3672 line(s)
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:   Match block: ["        {", "            rm_disable_gpu_state_persistence(sp, nv);", "        }", "        NV_SHUTDOWN_ADAPTER(sp, nv, nvl);", "        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);"]
trace: Hunk::get_replace_block: extracted 17 replacement line(s)
trace:   Replace block: ["        {", "            rm_disable_gpu_state_persistence(sp, nv);", "        }", "        if (NV_IS_GVI_DEVICE(nv))", "        {", "            nv->flags |= NV_FLAG_GVI_STOPPING;", "            synchronize_irq(nv->interrupt_line);", "            NV_TASKQUEUE_FLUSH();", "            rm_shutdown_gvi_device(sp, nv);", "            synchronize_irq(nv->interrupt_line);", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }", "        else", "        {", "            NV_SHUTDOWN_ADAPTER(sp, nv, nvl);", "        }", "        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);"]
trace: Hunk::has_changes: true
trace: Hunk::get_match_block: extracted 5 match line(s)
trace: Hunk::required_match_span: calculated required match span as 1 line(s) (first_match_idx=Some(3), last_match_idx=Some(3))
trace: DefaultHunkFinder::find_candidate_locations: match block len=5, required_match_span=1, target lines=3672
trace:   find_hunk_location_internal: match_block has 5 lines (entropy=true), target has 3672 lines
trace:   find_hunk_location_internal called for a hunk with 5 lines to match against 3672 target lines.
trace:     Attempting exact match for hunk (match block has 5 line(s))...
trace: tie_break_with_line_number: strategy='exact', hint=Some(3028), entropy=true
trace:       Found 1 exact match candidate at index: 3027
trace:     tie_break: Only one match found for 'exact' match at index 3027. No tie-break needed.
debug:     Strategy 1 (Exact): found unique exact match at index 3027.
trace:   Pruned candidates by min_span 1: 1 -> 1 candidate(s)
trace: DefaultHunkFinder::find_candidate_locations: returning 1 candidate(s)
debug:   Found 1 candidate location(s) for hunk. Testing sequentially...
trace:   Evaluating candidate 1/1 at location HunkLocation { start_index: 3027, length: 5 } (match_type: Exact)
debug:   Found location HunkLocation { start_index: 3027, length: 5 } with match type Exact. Applying changes.
debug:   try_apply_hunk_at_location: target line 3028 (length 5), match_type=Exact, total target lines=3672.
trace: Hunk::get_match_block: extracted 5 match line(s)
trace:     Match block lines: 5 | Total hunk lines: 18
trace:     Target slice to replace: ["        {", "            rm_disable_gpu_state_persistence(sp, nv);", "        }", "        NV_SHUTDOWN_ADAPTER(sp, nv, nvl);", "        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);"]
trace:     Ellipsis flags: has_ellipsis=false, is_literal_match=false, is_wildcard_gap_match=false
trace:     Applying hunk via exact logic.
debug:     Exact match replacement generated 17 line(s) to replace 5 line(s).
trace:     Replacement block content: ["        {", "            rm_disable_gpu_state_persistence(sp, nv);", "        }", "        if (NV_IS_GVI_DEVICE(nv))", "        {", "            nv->flags |= NV_FLAG_GVI_STOPPING;", "            synchronize_irq(nv->interrupt_line);", "            NV_TASKQUEUE_FLUSH();", "            rm_shutdown_gvi_device(sp, nv);", "            synchronize_irq(nv->interrupt_line);", "            free_irq(nv->interrupt_line, (void *)nvl);", "        }", "        else", "        {", "            NV_SHUTDOWN_ADAPTER(sp, nv, nvl);", "        }", "        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);"]
trace:   Splicing final replacement block into target lines: range [3027..3032], replacement line count=17
  try_apply_hunk_at_location: successfully spliced hunk at line 3028 (replaced 5 line(s), resulting target lines=3684)
trace:     Replaced lines: ["        {", "            rm_disable_gpu_state_persistence(sp, nv);", "        }", "        NV_SHUTDOWN_ADAPTER(sp, nv, nvl);", "        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);"]
debug:   Candidate 1/1 at HunkLocation { start_index: 3027, length: 5 } succeeded! Hunk applied cleanly.
debug:   HunkApplier: hunk 7 application outcome: Applied { location: HunkLocation { start_index: 3027, length: 5 }, match_type: Exact, replaced_lines: ["        {", "            rm_disable_gpu_state_persistence(sp, nv);", "        }", "        NV_SHUTDOWN_ADAPTER(sp, nv, nvl);", "        NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);"] }
trace:   HunkApplier: hunk 7 applied at line 3028 (len=5), delta=12, target lines now=3684
  Applying Hunk 7/7...
debug:     Successfully applied Hunk 7 at line 3028 via Exact
trace:     Replaced lines:
trace:       -         {
trace:       -             rm_disable_gpu_state_persistence(sp, nv);
trace:       -         }
trace:       -         NV_SHUTDOWN_ADAPTER(sp, nv, nvl);
trace:       -         NV_KMEM_CACHE_FREE_STACK(nvl->timer_sp);
debug: HunkApplier::into_content: assembling final content from 3684 line(s) (eof_newline=None, patch_ends_with_newline=true, original_ends_with_newline=true)
trace: HunkApplier::into_content: resulting content has 104646 bytes (3684 lines, ends_with_newline=true)
  DRY RUN: Evaluated changes for 'nv.c' (7 hunks, clean=true)
trace:   Generating diff for dry run...
debug: apply_patches_to_dir: completed 9 patch(es). all_succeeded=true, all_applied_cleanly=false

>>> Operation 1/9

>>> Operation 2/9

>>> Operation 3/9

>>> Operation 4/9

>>> Operation 5/9
error: --- FAILED to apply patch for: dkms.conf
warning:   - Hunk 1 failed: Best fuzzy match at line 4 (score: 0.692) was below threshold (0.700)
warning:     Failed Hunk Content:
warning:        DEST_MODULE_LOCATION[1]="/kernel/drivers/video"
warning:        MAKE[0]+="; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm module KERNEL_UNAME=${kernelver} KBUILD_EXTMOD=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build/uvm"
warning:        clean+="; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm clean"
warning:       +BUILT_MODULE_NAME[2]="nvidia-340xx-wq"
warning:       +BUILT_MODULE_LOCATION[2]="."
warning:       +DEST_MODULE_LOCATION[2]="/kernel/drivers/video"
trace: Hunk::get_match_block: extracted 3 match line(s)
trace: format_inline_diff: comparing 3 expected line(s) with 4 actual line(s)
debug: format_inline_diff: formatted inline diff generated (412 bytes, 7 lines, 7 tokens)
warning:     Near-miss candidate at line 4 (similarity: 69.2%, required: 70.0%):
warning:       - DEST_MODULE_LOCATION[1]="/kernel/drivers/video"
warning:       - MAKE[0]+="; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm module KERNEL_UNAME=${kernelver} KBUILD_EXTMOD=${dkms_tree}/${PACKAGE_NAME}/${PACKAGE_VERSION}/build/uvm"
warning:       - clean+="; IGNORE_PREEMPT_RT_PRESENCE=1 make -C uvm clean"
warning:       + DEST_MODULE_LOCATION[0]="/kernel/drivers/video"
warning:       + MAKE[0]="make module KERNEL_UNAME=${kernelver}"
warning:       + CLEAN="make clean"
warning:       + AUTOINSTALL="yes"

>>> Operation 6/9

>>> Operation 7/9

>>> Operation 8/9

>>> Operation 9/9

--- Summary ---
Successful operations: 8
Failed operations:     1
DRY RUN completed. No files were modified.
warning: Review the log for errors. Some files may be in a partially patched state.
````

## Final Target File(s)

> This section shows the state of the target files *after* the patch operation was attempted.

*Final file state is the same as the original state because `--dry-run` was active.*

## Discrepancy Check

> This section verifies that applying the patch and then creating a new diff from the result reproduces the original input patch. This is a key integrity check.

*Discrepancy check was skipped because `--dry-run` was active.*
