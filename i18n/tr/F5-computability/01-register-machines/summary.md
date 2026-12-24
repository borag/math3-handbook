---
title: Özet
source: content/F5-computability/01-register-machines/summary.md
source_hash: "c7bea6a9"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Algoritma, sonlu veriler üzerinde ayrık adımlarla işleyen, her adımı komutlar ve verilerle belirlenen sonlu bir komut listesidir (@sec:rgm-algorithms). Hilbert'in karar problemi, birinci mertebeden mantıkta geçerliliğe karar veren bir algoritma istiyordu. Böyle bir algoritmanın bulunmadığını ispatlamak için bütün algoritmaların kesin bir tanımı gerekir.
- Yazmaç makinesinin doğal sayılar tutan $R_0, R_1, \dots$ yazmaçları vardır. Program da $\mathrm{inc}(r)$, $\mathrm{dec}(r, k)$ ve $\mathrm{halt}$ komutlarından oluşan numaralı bir listedir (@def:rgm-machine, @def:rgm-program, @fig:rgm-instructions). Bir $(\ell; r_0, r_1, \dots)$ konfigürasyonu bir sonrakini belirler ve bir çalışmanın izi onun konfigürasyonlarını listeler (@def:rgm-configuration, @alg:rgm-run). Add, $3x + 3y + 2$ adım sonra $x + y$ ile durur (@prop:rgm-add, @fig:rgm-opening). Bir konfigürasyonu tekrar eden çalışma hiç durmaz (@fig:rgm-never-halts).
- $f \colon A \rightharpoonup B$ kısmi fonksiyonu $A$'nın bir alt kümesinde tanımlıdır. $f(a) \downarrow$ ve $f(a) \uparrow$ tanımlı olup olmadığını söyler ve $\simeq$ Kleene eşitliğidir (@def:rgm-partial-function). Bir program, $x$ girdisinde ancak ve ancak $f(x) \downarrow$ ise duruyorsa ve durduğunda $R_0$ içinde $f(x)$ varsa $f$'yi hesaplar. $f$'yi hesaplayan bir program varsa $f$ hesaplanabilirdir (@def:rgm-computable). Mult, $x(7y + 3) + 1$ adım sürer (@prop:rgm-mult, @fig:rgm-flowchart). Div, bölümü ve kalanı hesaplar ve $y = 0$ olduğunda hiç durmaz (@prop:rgm-div, @fig:rgm-division).
- goto, clear, copy ve call makroları yeni yazmaçlarla sade komutlara açılır ve bu açılım çalışmaları korur (@alg:rgm-expand, @prop:rgm-macro, @fig:rgm-macro). Böylece hesaplanabilir fonksiyonlar bileşke altında kapalıdır.
- $\pi(m, n) = T(m + n) + n$ eşlemesi ve bileşenleri hesaplanabilirdir (@alg:rgm-pair, @thm:rgm-pairing-computable, @fig:rgm-pairing). Yinelenen eşleme sonlu dizileri birebir örten biçimde kodlar ve uzunluğu ile terimleri hesaplanabilirdir (@thm:rgm-sequence-coding, @fig:rgm-prime-powers). Birebir örten $b$ tabanı ise dizgileri kodlar (@prop:rgm-strings). Böylece bir programın ihtiyaç duyduğu bütün veriler sayılardır.
- Bir kümenin gösterge fonksiyonu hesaplanabilirse küme karar verilebilirdir (@def:rgm-decidable). Çift sayılar, asal sayılar ve önerme mantığının totolojileri karar verilebilirdir. Karar verilebilir kümeler tümleyen, birleşim ve kesişim altında kapalıdır (@thm:rgm-decidable-closure).
- Her sayı, tek bir $P_e$ programının numarasıdır (@prop:rgm-numbering). Sayılabilir çoklukta hesaplanabilir fonksiyon, sayılamaz çoklukta $\mathbb{N} \to \{ 0, 1 \}$ fonksiyonu vardır ve $d$ köşegen fonksiyonu tamdır ama hesaplanabilir değildir (@thm:rgm-uncomputable-exists, @fig:rgm-counting).

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A \rightharpoonup B$ | bir kümeden diğerine kısmi fonksiyon | @sec:rgm-computable |
| $f(a) \downarrow$ | tanımlıdır; kısmi bir fonksiyonun değeri için söylenir | @sec:rgm-computable |
| $f(a) \uparrow$ | tanımsızdır; kısmi bir fonksiyonun değeri için söylenir | @sec:rgm-computable |
| $x \simeq y$ | Kleene eşitliği; iki taraf da tanımsızdır ya da ikisi de tanımlı ve eşittir | @sec:rgm-computable |
| $\varphi_e$ | $e$ numaralı programın hesapladığı kısmi fonksiyon | @sec:rgm-counting |
