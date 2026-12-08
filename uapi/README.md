Downstream CAF kernel UAPI headers (audio, vidc) copied 1:1 from the 4.4 kernel
(kernel/oneplus/msm8996 op3-22.2, include/uapi). The 4.14 port does not export them.
Needed by the msm8996 audio and media HALs. Long term: carry them in the kernel tree.
