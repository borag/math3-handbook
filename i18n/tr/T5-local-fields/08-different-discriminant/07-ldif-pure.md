---
title: "Derecesi asal olan saf cisimler"
source: content/T5-local-fields/08-different-discriminant/07-ldif-pure.md
source_hash: "ad1656d5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

T2, $\mathbb{Q}(\sqrt[3]m)$'nin tam sayılarını biraz çabayla buldu. $\sqrt[5]m$ ya da $\sqrt[7]m$ için bir tam taban uzun bir hesaptır. Diskriminant ise artık kolaydır, üstelik 2'den farklı bütün asallar için aynı anda.

::: theorem thm:ldif-pure (Derecesi asal olan saf cisimlerin diskriminantları) {lean="none: the proof is long and is left to a later pass"}
$p$, 2'den farklı bir asal ve $m > 1$, hiçbir asalın $p$-inci kuvvetine bölünmeyen bir tam sayı olsun. $E = \mathbb{Q}(\sqrt[p]m)$ olsun. O zaman $[E : \mathbb{Q}] = p$'dir ve
$$ d_E = (-1)^{\frac{p - 1}2}\, p^s \prod_{q \mid m,\ q \neq p} q^{p - 1} , \qquad s = \begin{cases} 2p - 1 & \text{eğer } p \mid m , \\ p - 2 & \text{eğer } p \nmid m \text{ ve } m^{p - 1} \equiv 1 \pmod{p^2} , \\ p & \text{öteki durumlarda.} \end{cases} $$ {#eq:ldif-pure}
:::

::: proof
$a = \sqrt[p]m$ ve $h(x) = x^p - m$ olsun.

*$m$'yi bölen $q$ asalları.* $r = v_q(m)$ olsun, dolayısıyla $1 \leq r \leq p - 1$'dir. $h(x)$'in $\mathbb{Q}_q$ üzerindeki Newton çokgeninin, eğimi $-\frac rp$ olan tek bir kenarı vardır ve bu kesir en sade biçimdedir. Demek ki her kökün değerlemesi $\frac rp$'dir ve $\mathbb{Q}_q(a)$ tam dallanır, derecesi $p$'dir. Özel olarak $h(x)$, $\mathbb{Q}_q$ üzerinde ve $\mathbb{Q}$ üzerinde indirgenemezdir. $m > 1$ olduğundan böyle bir asal vardır. $q \neq p$ ise genişleme uysaldır ve @thm:ldif-exponent gereğince $d = p - 1$'dir.

*$q = p$ durumu.* $ur - wp = 1$ olan $u, w \geq 0$ tam sayılarını seçin. $\Pi = \frac{a^u}{p^w}$ elemanının değerlemesi $v_p(\Pi) = \frac{ur}p - w = \frac1p$'dir. Demek ki bu bir yerel üreteçtir ve $\Pi^p = \frac{m^u}{p^{wp}} = c$, $v_p(c) = 1$ olan bir sayıdır. $\Pi$'nin minimal polinomu $x^p - c$'dir. @eq:ldif-eisenstein içinde yalnızca $i = p$ olan terim sonludur ve $d = p + p - 1 = 2p - 1$'dir.

*$p \nmid m$ ve $m^{p - 1} \equiv 1 \pmod{p^2}$ durumu.* Tek sayı olan $p$ için $u \mapsto u^p$ dönüşümü, $n = 1 > \frac1{p - 1}$ ile @lem:lcdv-p-power lemmasının 2. maddesi gereğince, $1 + p\mathbb{Z}_p$'den $1 + p^2\mathbb{Z}_p$'ye bir izomorfizmadır. Demek ki bir $u \in \mathbb{Z}_p$ için $m^{p - 1} = u^p$'dir ve $c = \frac mu$ birimiyle $m = m^p/m^{p - 1} = c^p$'dir. Mertebesi $p$ olan bir $\zeta$ birim köküyle şunu elde ederiz:
$$ x^p - m = (x - c) \cdot \prod_{j = 1}^{p - 1}(x - c\zeta^j) . $$
@thm:lunr-cyclotomic gereğince $c\zeta^j$ sayıları $\mathbb{Q}_p$ üzerinde eşleniktir. Demek ki $E$'nin $p$'nin üstündeki tamlamaları $\mathbb{Q}_p$ ve $\mathbb{Q}_p(\zeta)$'dır. İkincisi, $e = p - 1$ ve $f = 1$ ile uysaldır ve $s = p - 2$'dir.

*$p \nmid m$ ve $m^{p - 1} \not\equiv 1 \pmod{p^2}$ durumu.* Şunu düşünüyoruz:
$$ h(x + m) = x^p + \sum_{i = 1}^{p - 1} \binom pi m^{p - i}x^i + m^p - m . $$ {#eq:ldif-pure-shift}
$m(m^{p - 1} - 1)$ sabit terimi $p$'ye bölünür, $p^2$'ye bölünmez. $x^p$'ninki dışında öteki bütün katsayılar $p$'ye bölünür. Demek ki bu bir Eisenstein polinomudur. $x$'in katsayısı $pm^{p - 1}$'dir ve değerlemesi $1$'dir. @eq:ldif-eisenstein içinde $i = 1$ olan terim $p$'dir ve ötekilerin hepsi daha büyüktür. O hâlde $d = p$'dir.

*Öteki asallar.* $x^p - m$'nin diskriminantı $\pm p^pm^{p - 1}$'dir. Demek ki $pm$'yi bölmeyen bir asal dallanmaz.

*İşaret.* Cismin bir gerçek gömmesi ve $\frac{p - 1}2$ karmaşık gömme çifti vardır. @prop:nrmd-sign gereğince işaret $(-1)^{\frac{p - 1}2}$'dir.
:::

$p = 3$ için teorem @prop:nrmd-pure-cubic önermesidir. Orada $s = 1$ durumu $m \equiv \pm1 \pmod 9$ durumudur ve bu, $m^2 \equiv 1 \pmod 9$ koşuludur. @fig:ldif-pure küçük $m$'ler için üsleri gösterir.

::: figure fig:ldif-pure {fig=t5-ldif-pure width=0.95}
$2$'den $60$'a kadar küpsüz $m$'ler için $3$'ün $\mathbb{Q}(\sqrt[3]m)$'nin diskriminantındaki üssü. $3$, $m$'yi bölerse $5$, $m \equiv \pm1 \pmod 9$ için $1$ ve öteki bütün $m$'ler için $3$'tür. İçi boş noktalar, üssü $1$ olanlardır. Desenin periyodu, $8$'in ve $27$'nin katlarındaki boşluklar dışında, $9$'dur.
:::

::: example ex:ldif-fifth-root-seven ($\mathbb{Q}(\sqrt[5]7)$ cismi)
$p = 5$ ve $m = 7$ olsun. $7^2 = 49 \equiv -1 \pmod{25}$, dolayısıyla $7^4 \equiv 1 \pmod{25}$'tir. $7$ sayısı $\mathbb{Z}_5$'te bir beşinci kuvvettir. Demek ki $s = 3$'tür ve
$$ d_E = 5^3 \cdot 7^4 = 300125 . $$
$x^5 - 7$'nin diskriminantı $5^5 \cdot 7^4$'tür. Demek ki $\mathbb{Z}[\sqrt[5]7]$'nin $\mathcal{O}_E$ içindeki indeksi $5$'tir. $m = 2$ için $2^4 = 16$ ve $16 \not\equiv 1 \pmod{25}$'tir. Demek ki $\mathbb{Q}(\sqrt[5]2)$'nin diskriminantı $5^5 \cdot 2^4 = 50000$'dir ve tam sayılar halkası $\mathbb{Z}[\sqrt[5]2]$'dir.
:::

$m^{p - 1} \equiv 1 \pmod{p^2}$ koşulu seyrek bir olaydır. Sabit tutulan bir $p$ için, $p^2$ modülündeki $p(p - 1)$ birim sınıfının $p - 1$ tanesi için sağlanır, çünkü bu sınıflar $(\mathbb{Z}/p^2)^\times$ devirli grubunu oluşturur. $m = 2$ için bu özelliği taşıyan en küçük $p$ asalı $1093$'tür, sıradaki ise $3511$'dir. Demek ki $1093$'ün $\mathbb{Q}(\sqrt[1093]2)$'nin diskriminantındaki üssü $1091$'dir ve daha küçük olan, 2'den farklı bütün asallar için $p$'nin $\mathbb{Q}(\sqrt[p]2)$'nin diskriminantındaki üssü $p$'dir.

::: pitfall pit:ldif-pure (Üç varsayım)
$m$ sayısının çarpanı olan bir $p$-inci kuvvet olmamalıdır. Varsa önce ona bölün: $\mathbb{Q}(\sqrt[3]{54}) = \mathbb{Q}(\sqrt[3]2)$. Derece bir asal olmalıdır: $x^4 - m$ için eğim $-\frac24$ olabilir ve o zaman genişleme tam dallanmak zorunda değildir. Ayrıca $p$ tek sayı olmalıdır: $p = 2$ için $1 + 2\mathbb{Z}_2$ üzerindeki $u \mapsto u^2$ dönüşümü $1 + 4\mathbb{Z}_2$'ye bir izomorfizma değildir ve kuadratik cisimlerin $4$ modülünde kendi kuralı vardır.
:::

::: check chk:ldif-pure
1. $\mathbb{Q}(\sqrt[7]2)$ ve $\mathbb{Q}(\sqrt[5]{10})$'un diskriminantlarını hesaplayın.
2. $2 \leq m < 25$ olan, $5$'in $\mathbb{Q}(\sqrt[5]m)$'nin diskriminantındaki üssünün $3$ olduğu bütün $m$'leri bulun.
3. 2'den farklı hangi $p$ asalları ve hangi $m$'ler için $\mathbb{Z}[\sqrt[p]m]$, $\mathbb{Q}(\sqrt[p]m)$'nin tam sayılar halkasıdır?
:::
