---
layout: homepage
permalink: /
redirect_from:
  - /about/
  - /about.html
---

I'm a first-year **M.S. student in Electrical Engineering and Computer Science at [DGIST](https://www.dgist.ac.kr/)**, currently a researcher in the **Real-Time Computing Lab (RTCL)**. My work sits at the intersection of **real-time systems** and **efficient deep learning** — specifically, how to offload DNN inference from edge devices to servers so that results arrive both accurately *and* on time.

Right now I'm working on **image offloading for real-time DNN inference**. An IoT device has to send each image before a deadline, but wireless bandwidth is hard to predict. I'm looking for ways to give the server an image it can use whenever the deadline comes. This means reasoning about the trade-off between data fidelity, transmission cost, and end-to-end deadlines.

More broadly, I'm interested in **real-time systems for AI workloads**. Wireless bandwidth is only one source of timing variability: execution time also changes with the input and with other tasks competing for the same processors and memory. When tasks share a platform, the one with the earliest deadline isn't always the most important one. I want to understand how a system can still meet its deadlines under these conditions.
