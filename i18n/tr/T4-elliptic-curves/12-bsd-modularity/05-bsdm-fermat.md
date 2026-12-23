---
title: "Modülerlik teoremi ve Fermat"
source: content/T4-elliptic-curves/12-bsd-modularity/05-bsdm-fermat.md
source_hash: "c374dd74"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 12.4 bir eğriyi bir sivri formla eşleştirdi. Bu kısım her eğrinin kendi formu olduğunu ifade eder ve Fermat'nın son teoreminin bunun üzerine kurulan ispatını izler.

## Modülerlik teoremi

$\Gamma_0(N)$ grubu $\mathbb{H}$ üzerinde etki eder ve $\Gamma_0(N)\backslash\mathbb{H}$ bölüm uzayı, sivri uçları eklendiğinde, kompakt bir Riemann yüzeyidir. Bu, $\mathbb{Q}$ üzerinde tanımlı $X_0(N)$ modüler eğrisidir ve cinsi $\dim S_2(\Gamma_0(N))$'dir. Demek ki $X_0(11)$'in cinsi 1'dir ve 11a3'e izojen bir eliptik eğridir [@cremona1997].

::: theorem thm:bsdm-modularity (Modülerlik teoremi)
$E$, $\mathbb{Q}$ üzerinde kondüktörü $N$ olan bir eliptik eğri olsun. $S_2(\Gamma_0(N))$ içinde öyle bir $f = \sum b_n q^n$ yeni formu vardır ki her $n \ge 1$ için $b_n = a_n$ olur. Dolayısıyla $L(E, s) = L(f, s)$ olur ve $X_0(N)$'den $E$ üzerine, $\mathbb{Q}$ üzerinde tanımlı, sabit olmayan bir dönüşüm vardır.
:::

Bu sonucu, yani **modülerlik teoremi**ni (modularity theorem), ispatsız ifade ediyoruz. Taniyama sorunun bir biçimini 1955'te sordu, Shimura onu kesinleştirdi. Weil 1967'de, $L(E, s)$'nin ve burgularının fonksiyonel denklemlerinin, düzey kondüktör olmak üzere, modülerliği gerektirdiğini ispatladı [@weil1967].

Wiles bunu 1995'te, bir adımını Taylor ile birlikte tamamlayarak [@taylorwiles1995], yarı kararlı eğriler için ispatladı [@wiles1995]. Breuil, Conrad, Diamond ve Taylor 2001'de ispatı $\mathbb{Q}$ üzerindeki her eğriye genişletti [@breuil2001]. Kısım 12.4 gereğince bu teoremden @thm:bsdm-continuation çıkar.

## Frey eğrisi

@prop:dio-flt4 ve @def:dio-flt sonrasındaki açıklama gereğince Fermat'nın son teoremi 4 üssüne ve tek sayı olan asallara indirgenir. Euler $p = 3$ durumunu, T1'in açıkladığı gibi, doldurulabilen bir boşlukla ele aldı [@euler1770]. Bu yüzden $p \ge 5$ asal olsun ve sıfırdan farklı $a$, $b$, $c$ tam sayılarıyla
$$ a^p + b^p = c^p $$ {#eq:bsdm-fermat}
olduğunu varsayın. Ortak bir çarpana bölebilir ve $\gcd(a, b, c) = 1$ olduğunu varsayabiliriz. Sayılardan ikisini bölen bir asal üçüncüsünü de böler, bu yüzden sayılar ikişer ikişer aralarında asaldır. İki tek sayının toplamı çift olduğundan bunlardan tam olarak biri çifttir.

$p$ tek sayı olduğundan @eq:bsdm-fermat, $a^p + b^p + (-c)^p = 0$ olarak yazılır; bu, $a$, $b$, $-c$'ye göre simetriktir ve üçünün de işareti değişince değişmez. Yer değiştirerek $b$'yi çift alabiliriz. Gerekirse bütün işaretleri değiştirerek $a \equiv 3 \pmod 4$ alabiliriz. Şunları alın:
$$ A = a^p , \qquad B = b^p , \qquad C = c^p , \qquad A + B = C . $$
$a$ tek sayı iken $a^2 \equiv 1 \pmod 8$ olur, bu yüzden $A = a^p \equiv a \equiv 3 \pmod 4$ olur. $b$ çift ve $p \ge 5$ olduğundan $2^5 \mid B$ olur. Bunlara normalleştirilmiş çözümler deriz.

Frey, bir çözümün tuhaf özellikleri olan bir eliptik eğri vereceğini öne sürdü [@frey1986]. Çözümün **Frey eğrisi** (Frey curve) şudur:
$$ E_{A, B} : \ y^2 = x(x - A)(x + B) = x^3 + (B - A)x^2 - ABx . $$ {#eq:bsdm-frey}
$0$, $A$ ve $-B$ köklerinin farkları $A$, $B$ ve $C$'dir (@fig:bsdm-frey); bunların hepsi $p$'inci kuvvettir, bu yüzden diskriminant neredeyse bir $2p$'inci kuvvettir.

::: figure fig:bsdm-frey {fig=t4-bsdm-frey width=0.85}
Örnek olarak seçilen $A = 3$, $B = 5$ değerleri için $x(x - A)(x + B)$ kübiği; $-B$, $0$, $A$ kökleri $x$ ekseni üzerindedir. Kökler arasındaki üç aralık $B$, $A$ ve $A + B = C$'dir. $a^p + b^p = c^p$'nin bir çözümü için her aralık bir $p$'inci kuvvettir.
:::

::: proposition prop:bsdm-frey-discriminant (Frey eğrisi)
$(a, b, c)$, $p \ge 5$ olmak üzere @eq:bsdm-fermat denkleminin normalleştirilmiş bir çözümü ve $E_{A, B}$ onun Frey eğrisi olsun.

(a) @eq:bsdm-frey denklemi için $\Delta = 16(ABC)^2 = 16(abc)^{2p}$ ve $c_4 = 16(A^2 + AB + B^2)$ olur.

(b) $q$ tek sayı olan bir asal olsun. $q \nmid abc$ ise $E_{A, B}$'nin $q$'da iyi indirgemesi vardır. $q \mid abc$ ise @eq:bsdm-frey denklemi $q$'da minimaldir ve $E_{A, B}$'nin orada çarpımsal indirgemesi vardır.

(c) $E_{A, B}$'nin 2'de çarpımsal indirgemesi vardır. Dolayısıyla yarı kararlıdır ve kondüktörü $abc$'yi bölen asalların çarpımıdır.
:::

::: proof
(a) $y^2 = (x - e_1)(x - e_2)(x - e_3)$ için diskriminant, @sec:glaw-weierstrass gereğince, $16\prod_{i < j}(e_i - e_j)^2$'dir. $A$, $B$, $C$ farklarıyla bu, $16(ABC)^2$ verir. Katsayılar $a_2 = B - A$ ve $a_4 = -AB$'dir, bu yüzden $b_2 = 4(B - A)$, $b_4 = -2AB$ olur ve şunu elde ederiz:
$$ c_4 = b_2^2 - 24b_4 = 16(B - A)^2 + 48AB = 16(A^2 + AB + B^2) . $$

(b) $q \nmid abc$ ise $q \nmid \Delta$ olur ve indirgeme iyidir. $q \mid abc$ olsun. $a$, $b$, $c$ ikişer ikişer aralarında asal olduğundan $q$, $A$, $B$, $C$ sayılarından tam olarak birini böler. $q \mid A$ ise $A^2 + AB + B^2 \equiv B^2 \not\equiv 0$ olur. $q \mid B$ ise bu ifade $\equiv A^2 \not\equiv 0$ olur. $q \mid C$ ise $B \equiv -A$ olur ve ifade $\equiv A^2 - A^2 + A^2 = A^2 \not\equiv 0$ olur. Demek ki $q \nmid c_4$ olur. $u = q$ olan bir değişken dönüşümü $c_4$'ü $q^4$'e bölerdi, bu yüzden denklem $q$'da minimaldir. $q \mid \Delta$ ve $q \nmid c_4$ olduğundan indirgeme çarpımsaldır.

(c) Bunun için 2'de bir değişken dönüşümü gerekir; bunu @exr:bsdm-frey-two yapar. (c) kabul edilirse, kötü indirgemeli her asal $\Delta$'yı, dolayısıyla $abc$'yi böler ve her biri için $f_q = 1$ olur.
:::

Demek ki $E_{A, B}$'nin kondüktörü küçüktür ve diskriminantı bir $2p$'inci kuvvete yakındır. İspatı yürüten bu gerilimdir.

## Ribet teoremi

$\overline{\mathbb{Q}}/\mathbb{Q}$'nun Galois grubu, $E[p] \cong (\mathbb{Z}/p\mathbb{Z})^2$ $p$-burulması üzerinde $\mathrm{GL}_2(\mathbb{Z}/p\mathbb{Z})$ aracılığıyla etki eder; bu, @prop:isog-galois-gl2 temsilinin $p$ modülünde indirgemesidir. Modüler bir eğri için bu etki, eğrinin yeni formundan gelir ve Serre, etkinin, düzeyi etkinin kendisinden okunan bir formdan geldiği sanısını ileri sürdü [@serre1987]. Frey eğrisi için, $abc$'yi bölen ve tek sayı olan her $q$ asalında $v_q(\Delta) = 2p\,v_q(abc)$ olur; bu, $p$'nin bir katıdır. O zaman $E[p]$ üzerindeki etki $q$'yu görmez, bu yüzden $q$'nun düzeyden düşmesi beklenir [@serre1987]. 2'de minimal diskriminantın değerlemesi $2p\,v_2(b) - 8$'dir ve bu, $p$ ile bölünmez, bu yüzden 2 kalır. Ribet, Fermat için gereken durumu ispatladı [@ribet1990].

::: theorem thm:bsdm-ribet (Ribet)
$p \ge 5$ asal olsun ve $E_{A, B}$, @eq:bsdm-fermat denkleminin normalleştirilmiş bir çözümünün Frey eğrisi olsun. $E_{A, B}$ modülerse $S_2(\Gamma_0(2))$ sıfırdan farklı bir sivri form içerir.
:::

Teoremi ispatsız ifade ediyoruz. İspatı, $E[p]$ üzerindeki etkinin indirgenemez olmasını gerektirir ve Frey eğrileri için bu, Ribet'in açıkladığı gibi [@ribet1990], Mazur'un izojeniler üzerine çalışmasından çıkar [@mazur1977].

## Fermat'nın son teoremi

::: theorem thm:bsdm-flt (Fermat'nın son teoremi)
Her $n \ge 3$ tam sayısı için $x^n + y^n = z^n$ denkleminin pozitif tam sayılarda çözümü yoktur.
:::

::: proof
Her $n \ge 3$, 4 ile ya da tek sayı olan bir $p$ asalıyla bölünür ve T1'deki gibi, $n$ için bir çözüm o bölen için bir çözüm verir. 4 üssü @prop:dio-flt4, $p = 3$ ise Euler'in durumudur [@euler1770]. $p \ge 5$ olsun ve pozitif tam sayılarla $x^p + y^p = z^p$ olduğunu varsayın. O zaman yukarıdaki adımlar normalleştirilmiş bir $(a, b, c)$ çözümü ve onun $E_{A, B}$ Frey eğrisini verir. @prop:bsdm-frey-discriminant gereğince bu eğri yarı kararlıdır. @thm:bsdm-modularity teoreminin Wiles ile Taylor-Wiles'a ait yarı kararlı durumu gereğince modülerdir. @thm:bsdm-ribet gereğince $S_2(\Gamma_0(2))$ içinde sıfırdan farklı bir form vardır. Bu, @eq:bsdm-small-levels ile çelişir. Demek ki çözüm yoktur.
:::

İspat, $p = 3$ durumunu, @thm:bsdm-modularity, @thm:bsdm-ribet ve @eq:bsdm-small-levels sonuçlarını kaynaktan alır. @prop:bsdm-frey-discriminant önermesinin (c) maddesini ve indirgeme adımlarını @exr:bsdm-frey-two ve @exr:bsdm-deduce-flt alıştırmalarına bırakır. @fig:bsdm-proof-map zinciri çizer.

::: figure fig:bsdm-proof-map {fig=t4-bsdm-proof-map width=0.95}
Beş kutuluk bir zincir olarak, $p \ge 5$ için Fermat'nın son teoreminin ispatı. $a^p + b^p = c^p$'nin bir çözümü, yarı kararlı olan ve diskriminantı $16(abc)^{2p}$ olan Frey eğrisini verir. Wiles ve Taylor-Wiles onu, düzeyi $N = \prod_{q \mid abc} q$ olmak üzere modüler yapar. Ribet, Serre'in ardından, düzeyi 2'ye indirir. $S_2(\Gamma_0(2))$ uzayı 0'dır, bu bir çelişkidir.
:::

::: check chk:bsdm-fermat
1. @fig:bsdm-frey içindeki $A = 3$, $B = 5$ örnek değerleri için @eq:bsdm-frey denkleminin $\Delta$ ve $c_4$ değerlerini hesaplayın.
2. $\gcd(a, b, c) = 1$ olan bir çözüm için neden her zaman $2 \mid abc$ olur?
3. $S_2(\Gamma_0(2))$ sıfır olmasaydı ispat için ne gerekirdi?
:::
