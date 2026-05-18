# AWS Wavelength

## TLDR

AWS infrastructure embedded in 5G provider networks for ultra-low-latency mobile and edge applications.

## Use When

- Application users are mobile/5G devices.
- Millisecond latency to carrier network users is required.
- Workload benefits from placing compute and storage at the telecom edge.

## Do Not Use When

- You need on-prem AWS infrastructure: choose [[Outposts]].
- You need global CDN caching: choose [[Cloudfront]].
- You need static IP global routing: choose [[GlobalAccelerator]].

## Exam Clues

- "5G", "carrier edge", "single-digit millisecond latency to mobile users" = Wavelength.

