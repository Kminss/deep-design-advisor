# Regulation pack: South Korea

Last checked: 2026-12-03. Not legal advice. Several items come from secondary sources (law wikis, vendor guides). Before relying on a rule for a decision, check the current text on the National Law Information Center (law.go.kr) and, where it matters, with a professional.

## Commerce

**Right of withdrawal** — Act on the Consumer Protection in Electronic Commerce (전자상거래법), Art. 17
- Within 7 days of receiving the written contract terms. If goods arrive later than that, within 7 days of receiving them (or of supply starting). A longer period agreed by the parties applies instead.
- If goods differ from the advertisement or contract: within 3 months of receipt, or 30 days from when the consumer knew or could have known.
- Withdrawal can be restricted in listed cases (Art. 17(2), e.g. value substantially reduced by use), but the restriction must be disclosed in advance.
- Design impact: store both when the contract terms were delivered and when the goods were delivered; show withdrawal restrictions on product and order screens.
- Source: [Art. 17](https://korea.legal/wiki/%ec%a0%84%ec%9e%90%ec%83%81%ea%b1%b0%eb%9e%98-%eb%93%b1%ec%97%90%ec%84%9c%ec%9d%98-%ec%86%8c%eb%b9%84%ec%9e%90%eb%b3%b4%ed%98%b8%ec%97%90-%ea%b4%80%ed%95%9c-%eb%b2%95%eb%a5%a0/) (secondary)

**Transaction record retention** — same Act, Art. 6; Enforcement Decree Art. 6
- Advertising records 6 months; contract and withdrawal records 5 years; payment and supply records 5 years; complaint and dispute records 3 years.
- Marketplace intermediaries: only for records processed through their own systems.
- Design impact: keep these records separately from personal data that must be destroyed on account deletion.
- Source: [retention summary](https://thecheck.co.kr/online-store-transaction-record-retention/) (secondary)

**Cosmetics advertising** (industry: cosmetics) — Cosmetics Act (화장품법) Art. 13; Enforcement Rule Art. 22 and Annex 5
- Prohibited: claims that could be mistaken for medicines; implying a non-functional cosmetic is a "functional cosmetic"; false or misleading claims.
- Art. 14: claims must be substantiated; the regulator (MFDS) may request evidence.
- Enforcement exists: criminal penalties and advertising suspensions (MFDS actions reported 2025–2026).
- Design impact: product pages, displayed reviews, and AI-generated copy may need a claims review step.
- Sources: [Korea Cosmetic Association summary](https://kcia.or.kr/ad/about/law.php), [MFDS suspension report](https://www.cosinkorea.com/mobile/article.html?no=56638)

## Notifications

**Marketing messages** — Act on Promotion of Information and Communications Network Utilization (정보통신망법), Art. 50
- Prior explicit opt-in is required for commercial advertising messages (Art. 50(1)).
  - Exception (Enforcement Decree Art. 61(1)): contact obtained through a transaction may receive ads for the same kind of goods within 6 months after the transaction ends.
- Night sending (21:00–08:00) needs separate prior consent; it is not a blanket ban. Email is exempt (Decree Art. 61(2)).
- Messages must state the sender's name and contact, and how to refuse or withdraw consent (Art. 50(4)). Exact format details such as where "(광고)" goes come from the decree and regulator guides — not confirmed against the primary text.
- Consent must be re-confirmed every 2 years from the consent date (Art. 50(8), Decree Art. 62-3).
- When consent is given, refused, or withdrawn, notify the result (fact, date, outcome) within 14 days (Decree Art. 62-2).
- Design impact: store consent date per recipient and channel; schedule re-confirmation; separate night-time consent.
- Sources: [Art. 50](https://korea.legal/wiki/%ec%a0%95%eb%b3%b4%ed%86%b5%ec%8b%a0%eb%a7%9d-%ec%9d%b4%ec%9a%a9%ec%b4%89%ec%a7%84-%eb%b0%8f-%ec%a0%95%eb%b3%b4%eb%b3%b4%ed%98%b8-%eb%93%b1%ec%97%90-%ea%b4%80%ed%95%9c-%eb%b2%95-21/), [Decree Art. 61](https://korea.legal/wiki/%ec%a0%95%eb%b3%b4%ed%86%b5%ec%8b%a0%eb%a7%9d-%ec%9d%b4%ec%9a%a9%ec%b4%89%ec%a7%84-%eb%b0%8f-%ec%a0%95%eb%b3%b4%eb%b3%b4%ed%98%b8-%eb%93%b1%ec%97%90-%ea%b4%80%ed%95%9c-%eb%b2%95-18/), [Decree Art. 62-2](https://korea.legal/wiki/%ec%a0%95%eb%b3%b4%ed%86%b5%ec%8b%a0%eb%a7%9d-%ec%9d%b4%ec%9a%a9%ec%b4%89%ec%a7%84-%eb%b0%8f-%ec%a0%95%eb%b3%b4%eb%b3%b4%ed%98%b8-%eb%93%b1%ec%97%90-%ea%b4%80%ed%95%9c-%eb%b2%95-20/) (secondary), [night sending guide](https://solapi.com/guides/policyguidelines), [2-year re-confirmation guide](https://help.stibee.com/tip/agree-to-receive-advertising-information) (vendor guides)

**KakaoTalk business notifications (알림톡)**
- Templates are reviewed by Kakao, normally within 2 business days; rejected templates must be fixed and resubmitted.
- Any advertising content, even partial (discounts, events, purchase nudges), makes a template unsendable. Send marketing through a separate channel.
- Source: [Kakao review guide](https://kakaobusiness.gitbook.io/main/ad/infotalk/audit)

## Privacy

**Personal Information Protection Act (개인정보보호법)**
- Outsourced processing (Art. 26): disclose the outsourced work and the processors, e.g. on the website. Since the 2023 amendment, sub-outsourcing needs the original controller's consent (Art. 26(6)).
- Cross-border transfer (Art. 28-8, in force 2023-09-15): sending data to, or storing it with, overseas vendors triggers transfer requirements. Routes other than consent now exist, each with its own conditions.
- Publicly available personal data may be processed without separate consent only within the scope the person can objectively be taken to have accepted (Supreme Court 2016. 8. 17. 2014다235080). The PIPC published guidance on processing public personal data in 2024-07. Whether a given collection fits is a question for a professional.
- Sources: [Art. 26 commentary](https://wikidocs.net/230546), [2023 amendment commentary](https://www.cio.com/article/3523308/), [amended Act (KLRI)](https://elaw.klri.re.kr/kor_service/lawViewTitle.do?hseq=62389), [2014다235080 summary](https://korea.legal/wiki/2014%eb%8b%a4235080/)

## Mobile apps

**Alternative payments on the Korean App Store** — StoreKit External Purchase Entitlement (KR)
- Only for apps on the Korean storefront, in a new binary distributed only there; cannot be combined with Apple in-app purchase in the same app.
- Commission still applies: 26% of the price paid by the user (VAT-inclusive basis). Requires an approved payment provider, an in-app disclosure sheet, and monthly sales reports by the 15th.
- Source: [Apple KR support page](https://developer.apple.com/kr/support/storekit-external-entitlement-kr/)

**Seller information on the store**
- Developers based in Korea show contact details on the product page under e-commerce rules; a business registration number is shown automatically once the paid-apps agreement is signed.
- Source: [Korea compliance information](https://developer.apple.com/kr/help/app-store-connect/manage-compliance-information/manage-korea-compliance-information/)

## Monetization (individual developers)

- Selling on the App Store as a Korea-based individual requires a business registration number in the paid-apps tax forms (Apple help, per the source above).
- Value-Added Tax Act Art. 8: registration within 20 days of starting a business — secondary source, primary text not confirmed. Source: [case write-up](https://guide.taxmedicenter.com/case/ebay-seller-late-registration/)
- Mail-order business report (통신판매업 신고): reported exemption below 50 transactions in the previous year, among other conditions — secondary source. Source: [Newsis](https://www.newsis.com/view/NISX20200729_0001111296)
- How ad income is classified for tax, and late-registration penalties: not confirmed. Needs an accountant.
