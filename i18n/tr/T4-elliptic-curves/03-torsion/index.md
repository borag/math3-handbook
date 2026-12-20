---
title: Burulma noktaları ve Nagell-Lutz teoremi
source: content/T4-elliptic-curves/03-torsion/index.md
source_hash: "00c19b84"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$y^2 = x^3 + 1$ eğrisinde $P = (2, 3)$ noktası altı adımdan sonra $O$'ya geri döner: $6P = O$ (@prop:glaw-e1-z6). $y^2 = x^3 - 2$ eğrisinde ise $P = (3, 5)$ noktası hiç geri dönmez. Katları olan $2P = (129/100, -383/1000)$ ve $3P = (164\,323/29\,241, -66\,234\,835/5\,000\,211)$ noktalarının koordinatları gitgide uzar (@fig:tors-opening).

::: figure fig:tors-opening {fig=t4-tors-opening width=0.95}
İki türlü rasyonel nokta. Solda: $y^2 = x^3 + 1$ eğrisinde $P = (2, 3)$ noktasının katları beş noktadan geçer ve $6P$ noktasında $O$'ya döner. Sağda: $y^2 = x^3 - 2$ eğrisinde $P = (3, 5)$ noktasının katları uzaklaşır ve paydaları her adımda büyür.
:::

Bu bölümde $\mathbb{Q}$ üzerindeki bir eliptik eğrinin sonlu mertebeli noktaları incelenir. İlk araçlar cebirseldir. Mertebesi 2 olan noktalar kübiğin kökleridir, mertebesi 3 olan noktalar bükümlerdir ve $\psi_n$ bölme polinomları mertebesi $n$ olan noktaları bulur.

Ana sonuç Nagell ve Lutz teoremidir. $a$ ve $b$ tam sayı olmak üzere $y^2 = x^3 + ax + b$ eğrisi üzerindeki sonlu mertebeli bir noktanın koordinatları tam sayıdır ve bu noktanın $y$ değeri ya 0'dır ya da karesi $4a^3 + 27b^2$ sayısını bölen bir sayıdır. Geriye sonlu bir aday listesi kalır ve grup işlemi her adayı test eder. İspat, koordinatların paydalarını izlemek için T1'deki $p$-adik değerlemeyi kullanır.

İkinci yöntem, eğriyi bir asal modülünde indirger. Burulma alt grubu indirgenmiş eğrinin grubuna gömülür, bu yüzden mertebesi her $\#\tilde{E}(\mathbb{F}_p)$ sayısını böler. Bölüm, ispatsız ifade ettiği iki teoremle biter: bir eğrinin sonlu sayıda tam sayı koordinatlı noktası olduğunu söyleyen Siegel teoremi ve $\mathbb{Q}$ üzerinde burulma olarak yalnızca on beş grubun ortaya çıktığını söyleyen Mazur teoremi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir eğrinin 2. ve 3. mertebeden noktalarını bulmak ve $\psi_n$ bölme polinomlarını hesaplamak;
- Nagell-Lutz teoremini varsayımlarıyla birlikte ifade etmek ve onu bir eğrinin burulma alt grubunu bulmak için kullanmak;
- teoremi, paydasında $p$ bulunan noktaların oluşturduğu $E(p^k)$ alt grupları üzerinden ispatlamak;
- bir eğriyi iyi indirgemesi olan bir asal modülünde indirgemek ve nokta sayarak burulma alt grubunu sınırlamak;
- Siegel ve Mazur teoremlerini ifade etmek ve on beş burulma grubunun her biri için bir eğri yazmak.

## Ön koşullar

Bölüm 2'den grup işlemini (@def:glaw-group, @thm:glaw-group-law), formüllerini (@eq:glaw-short-add, @prop:glaw-formulas), diskriminantı (@def:glaw-discriminant, @thm:glaw-nonsingular-delta) ve izin verilebilir değişken dönüşümlerini (@def:glaw-change) bilmeniz gerekir. Bölüm 1'den bükümleri (@def:cubc-flex) ve kesişim katlılığını (@def:cubc-multiplicity) bilmeniz gerekir. A3'ten bir değişmeli grubun [[torsion-subgroup|burulma alt grubunu]] (@def:fab-torsion) bilmeniz gerekir. T1'den [[p-adic-valuation|$p$-adik değerlemeyi]] (@def:cheb-valuation) bilmeniz gerekir. N5'ten [[complex-torus|karmaşık toru]] ve onun eğrisini (@prop:ell-torus-curve) bilmeniz gerekir.
