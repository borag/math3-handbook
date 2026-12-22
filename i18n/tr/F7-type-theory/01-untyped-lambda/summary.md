---
title: Özet
source: content/F7-type-theory/01-untyped-lambda/summary.md
source_hash: "f6d426c1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

- Church'ün $\lambda x.M$ ifadesi, $x$ noktasında değeri $M$ olan fonksiyondur ve $F A$, $F$'yi $A$'ya uygular (@sec:ulc-rules). Birden çok argümanlı bir fonksiyon, değerleri fonksiyon olan tek argümanlı bir fonksiyondur. Saf hesap yalnızca değişkenleri, uygulamayı ve $\lambda$'yı tutar. Tek hesaplama kuralı olan β, bağlı değişkenin yerine argümanı koyar.
- Saf λ-terimleri, değişkenlerden uygulama ve soyutlama ile kurulan ağaçlardır (@def:ulc-term, @fig:ulc-tree). $\operatorname{FV}(M)$, $M$'nin serbest değişkenlerinin kümesidir (@def:ulc-free-variables). Yalnızca bağlı değişkenlerinin adları farklı olan terimler α-denktir ve eşit sayılır (@def:ulc-alpha, @prop:ulc-alpha).
- $M[x := N]$ yerine koyması, $x$'in serbest bulunuşlarını $N$ ile değiştirir ve $N$'nin bir serbest değişkenini yakalayacak bir $\lambda$'yı yeniden adlandırır (@def:ulc-substitution, @fig:ulc-capture). $x \notin \operatorname{FV}(L)$ olduğunda iki yerine koyma, yerine koyma lemması ile yer değiştirebilir (@thm:ulc-substitution-lemma).
- De Bruijn indisleriyle bir bağlı değişken, kendisiyle bağlayıcısı arasındaki $\lambda$ düğümlerinin sayısıdır (@def:ulc-de-bruijn, @fig:ulc-de-bruijn). İndisler üzerindeki kaydırma ve yerine koyma, yeniden adlandırma gerektirmez (@def:ulc-shift, @alg:ulc-subst, @prop:ulc-shift). İki terim ancak ve ancak çevirileri eşitse α-denktir ve yerine koyma ile çeviri yer değiştirir (@alg:ulc-parse, @thm:ulc-de-bruijn). Lean'in çekirdeği bağlı değişkenleri bu biçimde saklar.
- β-indirgeme, bir terimin herhangi bir yerinde $(\lambda x.M) N$ ifadesini $M[x := N]$ ifadesine indirger. η-indirgeme ise $x \notin \operatorname{FV}(M)$ olduğunda $\lambda x.M x$ ifadesini $M$'ye indirger (@def:ulc-beta-eta). Normal biçimi olan terime zayıf normalleşen, sonsuz indirgemesi olmayan terime güçlü normalleşen terim denir (@def:ulc-normalizing). $\Omega$'nın normal biçimi yoktur. $(\lambda x.y)\,\Omega$ teriminin ise hem bir normal biçimi hem de sonsuz bir indirgemesi vardır (@prop:ulc-omega, @fig:ulc-omega).
- Bir bağıntı, art arda adımları elmas özelliğini taşıdığında konfluenttir (@def:ulc-confluent). β-adımları, sıfır adıma izin verilse bile elmas özelliğini taşımaz (@prop:ulc-diamond-fails, @fig:ulc-diamond). Ancak paralel indirgeme bu özelliği taşır (@def:ulc-parallel, @lem:ulc-parallel), çünkü $M$'nin her paralel indirgenmiş terimi, tek bir paralel adımda $M^*$ tam açılımına ulaşır (@def:ulc-development, @thm:ulc-triangle, @fig:ulc-development, @fig:ulc-triangle). Döşeme lemması (@lem:ulc-tiling) ile bu, Church-Rosser teoremini ispatlar (@thm:ulc-church-rosser). Böylece bir terimin en çok bir normal biçimi vardır ve hesap tutarlıdır (@prop:ulc-unique-normal-form). η de konfluenttir (@prop:ulc-eta-confluent).
- Normal sıra en soldaki redeksi, uygulamalı sıra ise en soldaki en içteki redeksi indirger (@alg:ulc-reduce, @fig:ulc-strategies). Normal sıra, bir normal biçim olduğunda ona her zaman ulaşır (@thm:ulc-normalization). Uygulamalı sıra ise fonksiyonun sildiği bir argüman üzerinde sonsuza kadar çalışabilir. Lean'in `whnf` fonksiyonu zayıf baş normal biçimde durur, `#reduce` ise normal biçime kadar devam eder.
- Tipsiz hesap, Church sayıları ve sabit nokta kombinatörü $Y$ ile her hesaplanabilir fonksiyonu hesaplar. Bu yüzden bazı terimlerin normal biçimi yoktur ve Church'ün 1932 tarihli sistemi gibi bu hesap üzerine kurulan bir mantık tutarsızdır (bu bölümün sonundaki Bağlantı kısmına bakın). Çare, Bölüm 2'den itibaren gelen tiplerdir.

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $\operatorname{FV}(M)$ | bir λ-teriminin serbest değişkenlerinin kümesi | @sec:ulc-terms |
| $M[x := N]$ | $x$'in serbest bulunuşlarının yerine $N$ konmuş $M$ terimi; yakalamayı önlemek için bağlı değişkenler yeniden adlandırılır | @sec:ulc-substitution |
| $\ulcorner M \urcorner$ | adlandırılmış bir terimin de Bruijn indislerine çevirisi | @sec:ulc-de-bruijn |
| $\mathrm{shift}^d_c(M)$ | $M$'nin, en az $c$ olan her indisine $d$ eklenmiş hâli | @sec:ulc-de-bruijn |
| $M \to_\beta N$ | β-indirgemenin bir adımı | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_\beta N$ | sıfır ya da daha fazla adımlı β-indirgeme | @sec:ulc-beta-eta |
| $M \to_\eta N$ | η-indirgemenin bir adımı | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_\eta N$ | sıfır ya da daha fazla adımlı η-indirgeme | @sec:ulc-beta-eta |
| $M \twoheadrightarrow_{\beta\eta} N$ | sıfır ya da daha fazla adımlı βη-indirgeme | @sec:ulc-beta-eta |
| $\mathrm{SN}$ | güçlü normalleşen terimlerin kümesi | @sec:ulc-beta-eta |
| $\nu(M)$ | güçlü normalleşen bir terimin en uzun indirgemesinin uzunluğu | @sec:ulc-beta-eta |
| $M \Rightarrow N$ | paralel indirgeme; herhangi bir redeks kümesi aynı anda indirgenir | @sec:ulc-confluence |
| $M^*$ | $M$'nin tam açılımı; $M$'nin her redeksi indirgenmiştir | @sec:ulc-confluence |
