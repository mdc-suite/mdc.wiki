# The Multi Dataflow Composer Tool

**Reconfigurable systems** represent a good compromise among the flexibility of General Purpose (GP) devices, e.g. the processors of common notebooks, and the high-performance characterizing dedicated hardware systems, e.g. the Application Specific Integrated Circuits (ASICs). Reconfigurable systems are typically dedicated devices capable of modifying their functionality, possibly also at runtime.

The **Multi-Dataflow Composer** (**[MDC](https://github.com/mdc-suite/mdc/wiki/MDC-Overview)**) tool is able to **automatically** generate runtime reconfigurable hardware platforms. MDC, starting from a set of applications described as dataflow models, is able to generate a multi-functional dataflow specification embedding all the given input ones and, then, to assemble the reconfigurable system capable of correctly executing them one at a time.

The MDC tool addresses following challanges:

* **mastering design complexity** of runtime reconfigurable systems targeting multimedia technologies, such as those for the creation and fruition of audio/video contents:  to this aim, the dataflow formalism is exploited to automate the mapping process of the different software components on the specialized and highly-optimized hardware modules;

* **mastering functional complexity** of modern multimedia systems: MDC is able to automatically process the dataflow specifications of the different applications and to provide a multi-functional heterogeneous and flexible specification of the overall requested system behaviours to be implemented, again automatically, over a reconfigurable architecture;

* **optimally managing resources availability**: MDC tends to optimize computational resources usage to provide, as output of the entire toolchain, a runtime reconfigurable platform where power consumption and area occupation are minimized.

MDC can be successfully employed in those **contexts** where various functionalities have to be efficiently supported at an extremely low technology cost (e.g. area and power budget are limited). That is why the tool is extremely suitable for multimedia application, in particular to provide video and image processing **over portable battery-powered platforms**. The tool can be useful also to assemble bio-medical signal processing wearable or implantable devices.

The Multi-Dataflow Composer Tool was born in the context of the **_RPCT – Reconfigurable Platform Composer Tool_** Project. More info about MDC are available in the [RPCT website](https://sites.unica.it/rpct/) and in the [IDEA Lab Youtube Channel](https://www.youtube.com/playlist?list=PLql1YxTzHalZztJPu7wn0uzAYbr81QTpH).
