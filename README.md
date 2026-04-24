**About damo266d.aar**

damo266d.aar is a plugin of vcat-d(https://github.com/Video-Codec-Acid-Test-VCAT/vcat-d.git) for benchmarking the performance of damo266d decoder(only include 64-bit version).
You can follow the build instructions of vcat-d to integrate damo266d into vcat-d with an additional patch
1. cd vcat-d directory
2. copy damo266d.aar to decoder-plugins/ directory, if it doesn't exist, create one
3. apply patch 0001-allow-to-choose-sw-decoders-other-than-vvdec-dav1d.patch
4. ./gradlew :app:assembleRelease

**Usage Statement for damo266d.aar library**

Copyright Notice: © 2026 Alibaba Damo (Hangzhou) Technology Co., Ltd. All Rights Reserved.
By downloading, installing, copying, or otherwise using this library (the "Software"), you agree to be bound by all terms of this Statement.

1. Scope of Authorization
This Software is licensed for non-commercial use only, including but not limited to:
    a. Personal learning, research, and testing
    b. Classroom teaching by educational institutions

2. Prohibition of Commercial Use
Commercial use of this Software or its derivatives is strictly prohibited.
"Commercial use" includes, without limitation:
	a. Integrating the Software into any product, system, or platform that provides paid services;
	b. Generating direct or indirect economic benefit (including but not limited to advertising revenue, membership fees, or service fees) through the use of the Software;
	c. Internal use by a company or organization for commercial projects, commercial data analysis, or commercial content production;
	d. Providing outsourced, consulting, or custom development services based on the Software for a fee.
If you wish to use the Software for commercial purposes, you must obtain prior written authorization from us. Contact for authorization: [<yan.ye@alibaba-inc.com>]

3. Watermark and Identification Protection
    a. No Removal or Alteration: You shall not remove, hide, obscure, blur, or modify any watermark, copyright notice, identification, or other identifying information contained in the output of the Software by any means.
    b. No Circumvention: You shall not develop, distribute, or use any tool or method designed to automatically remove or circumvent the watermarking mechanism of the Software.
    c. Integrity of Watermark: Even if the output content is subsequently edited, cropped, composited, or converted to another format, you shall make the best reasonable effort to preserve the recognizability of the watermark.

4. Prohibited Conduct
In addition to the foregoing, you shall not:
    a. Reverse engineer, decompile, or attempt to derive the source code of the Software (except as expressly permitted by applicable law);
    b. Provide the Software as a service (SaaS) to any third party;
    c. Remove this Statement or our copyright notice from modified versions of the Software distributed by you.

5. Reservation of Rights
All rights not expressly granted in this Statement are reserved by us. Any unauthorized use may constitute an infringement of our intellectual property rights, and we reserve the right to pursue legal liability in accordance with applicable law.

6. Disclaimer of Warranties
THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, AND NON-INFRINGEMENT. IN NO EVENT SHALL WE BE LIABLE FOR ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL, OR EXEMPLARY DAMAGES ARISING OUT OF OR IN CONNECTION WITH THE USE OF THE SOFTWARE.

7. Consequences of Breach
If you breach any term of this Statement:
	a. The authorization granted to you will automatically terminate, and you must immediately cease using and destroy all copies of the Software in your possession;
	b. We reserve the right to initiate legal proceedings, claim damages (including reasonable attorneys' fees), and seek injunctive relief for such breach.
Contact for Authorization: [<span style="color: blue;">Ye,Yan/Alibaba</span>] · [<yan.ye@alibaba-inc.com>]
