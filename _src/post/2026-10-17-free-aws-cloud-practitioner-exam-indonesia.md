# [Cloud] How I Got the AWS Cloud Practitioner Exam for Free in Indonesia

```
Date-published: 2026-10-17 08:30
Date-written: 2026-12-18
Tags: #Cloud
```

---

> **TL;DR:** AWS has a program for Indonesia called Get AWS Certified: Foundational, "AWS Ada Untuk Indonesia". I filled in one form on its page and a 100% exam voucher landed in my inbox a moment later, with no course to finish first. I used it on the Cloud Practitioner exam and passed on 17 October 2026.

## 0x01. HOW I FOUND IT

The AWS Certified Cloud Practitioner exam (CLF-C02) costs USD 100. I wanted it as my first AWS cert, so in early October I went looking for a free way in.

I found one while reading AWS's announcement of IndonesiapandAI, its national skilling program for Indonesia. The announcement linked to a program page with three cards: a Cloud Essentials learning plan, a Machine Learning and Generative AI learning plan, and a third card called "Raih Peluang Karir Baru" (roughly "grab a new career opportunity"). That third card offers a 100% promo code for one Foundational exam, while supplies last.

<img src="../img/2026-10-17-aws-voucher/program-page.webp" alt="The AWS program page with three cards: Cloud Essentials, Machine Learning and Generative AI, and Raih Peluang Karir Baru with the link Dapatkan voucher sertifikasi Anda" width="1200" height="610" loading="lazy" style="height:auto;border:1px solid #333">

It was around 1 a.m. on 4 October 2026 when I opened it.

## 0x02. READ THE TERMS FIRST

The card links to its own terms and conditions. The parts that matter:

- The offer runs from 00:01 WIB on 25 November 2025 to 23:59 WIB on 30 June 2026.
- It's for people located in Indonesia who reach it through this Indonesian page, aged 18 or older.
- One code per person, while supplies last.
- The code works for one exam: AWS Certified Cloud Practitioner or AWS Certified AI Practitioner.
- It can't be combined with other offers or discounts.
- You can't share the code publicly.

Look at the dates again. I signed up on 4 October 2026, more than three months after the offer was supposed to end, and the code still came. I don't know if AWS quietly extended it or just never updated the page. When I checked on 18 December 2026, the page still showed the voucher card. I haven't submitted the form again since then, so I can't tell you it still sends codes. What I can tell you is that trying costs you one form.

## 0x03. CLAIM THE VOUCHER

1. Open the [program page](https://pages.awscloud.com/APAC-aware-PT-Build-Skills-2025-reg_LP.html).
2. On the "Raih Peluang Karir Baru" card, click **Dapatkan voucher sertifikasi Anda** ("get your certification voucher"). A form pops up.
3. Fill in the form. It's in Indonesian, and every field except the last checkbox is required:

<img src="../img/2026-10-17-aws-voucher/signup-form.webp" alt="The sign-up form in two parts: business email, first name, last name, phone number, company name, country, postal code, industry, job role, AWS usage level, usage type, job title, an optional marketing checkbox and the Kirimkan button" width="1100" height="800" loading="lazy" style="height:auto;border:1px solid #333">

In English, the fields are: business email, first name, last name, phone number, company name, country or region, postal code, industry, job role, AWS usage level, usage type and job title. The checkbox at the bottom only asks whether AWS may send you marketing, so you can leave it empty.

The first field asks for a business email. I used the address on my own domain. I didn't try Gmail, so I can't say if it gets accepted.

4. Click **Kirimkan** (submit) and check your inbox.

My email came from `aws-marketing-email-replies@amazon.com`, with a subject that starts with "Terima kasih telah Bergabung dalam Tantangan Ini" ("thank you for joining this challenge"). It holds one voucher code and links to the two exams it covers. I got it the moment the form went through. I didn't have to start or finish either learning plan.

<img src="../img/2026-10-17-aws-voucher/voucher-email.webp" alt="The voucher email from AWS with the code covered in red, followed by links to AWS Certified Cloud Practitioner and AWS Certified AI Practitioner" width="540" height="515" loading="lazy" style="height:auto;border:1px solid #333">

The code works once, and the terms forbid sharing it in public. If you post a screenshot of this email, cover the code first, like I did above.

## 0x04. REDEEM IT AT PEARSON VUE

AWS exams are booked through Pearson VUE, but you start from AWS:

1. Sign in to your AWS Certification account at [aws.amazon.com/certification](https://aws.amazon.com/certification/).
2. Pick the exam: Cloud Practitioner (CLF-C02) or AI Practitioner (AIF-C01). I picked CLF-C02.
3. You land on Pearson VUE. Choose the language, online or test center, and a date.
4. At checkout, enter the voucher code. The total drops to zero:

<img src="../img/2026-10-17-aws-voucher/pearson-checkout.webp" alt="Pearson VUE order total: subtotal 100.00, voucher minus 100.00 labeled AWS Ada Untuk Indonesia, estimated total due USD 0.00" width="760" height="330" loading="lazy" style="height:auto;border:1px solid #333">

The checkout showed no expiry date for the code. I booked the same night I got it, on 4 October, for an exam on 9 October. An offer that's already past its own end date could close any day, and I didn't want to find out the hard way.

### If you're on Linux

Online exams run in Pearson's OnVUE app, and OnVUE needs Windows 10 or 11 (64-bit) or macOS 14 and up. Pearson's technical requirements list Linux as unsupported, and virtual machines aren't allowed either. My daily driver is Alpine Linux, so I took the exam on a spare laptop running Windows 10. If you don't have a Windows or Mac machine around, book a Pearson VUE test center instead.

Pearson asks you to run its system test on the same device and network you'll use on exam day. Do that before the day, not an hour before check-in.

### Rescheduling

You can move an AWS exam appointment twice. For a third change, AWS makes you cancel and book again. Its FAQ also says you can't cancel or reschedule once you're inside the 24 hours before your exam. I moved mine more than once before I settled on 17 October. With a code from an offer that's past its end date, I wouldn't cancel and count on it being accepted a second time.

## 0x05. MY TIMELINE

| Date (WIB) | What happened |
|---|---|
| 4 Oct 2026, around 01:00 | Found the program page, sent the form, got the code by email |
| 4 Oct 2026 | Booked CLF-C02 online for 9 October |
| Before the exam | Moved the appointment, last to Saturday 17 October, 08:30 |
| 17 Oct 2026, 08:30 | Took the exam on OnVUE and passed |

From form to certificate took 13 days. How I studied is a story for a separate post.

## 0x06. AFTER YOU PASS: A 50% VOUCHER

Passing gives you more than the badge. After my result came through, a 50% discount voucher appeared in my AWS Certification account. AWS lists it as a benefit of being certified, and you can use it for recertification or for any other AWS exam. Mine is going to Solutions Architect Associate.

So the free voucher is worth more than one exam. Pass CLF-C02 and your next AWS exam costs half.

## References

- [Program page: Jadilah Talenta yang Membangun Masa Depan Digital Indonesia](https://pages.awscloud.com/APAC-aware-PT-Build-Skills-2025-reg_LP.html)
- [Terms and conditions of the offer](https://pages.awscloud.com/APAC-aware-PT-Build-Skills-2025-TnC_LP.html)
- [From classrooms to careers: how AWS is building Indonesia's AI-ready workforce (IndonesiapandAI announcement)](https://www.aboutamazon.sg/news/aws/from-classrooms-to-careers-how-aws-is-building-indonesias-ai-ready-workforce)
- [AWS Certification FAQs (rescheduling)](https://aws.amazon.com/certification/faqs/)
- [OnVUE technical requirements (PDF)](https://www.pearsonvue.com/content/dam/VUE/vue/en/documents/tech-specs/online-proctored/onvue-technical-requirements.pdf)
- [AWS Certification benefits](https://aws.amazon.com/certification/benefits/)

Keep Moving Forward.
