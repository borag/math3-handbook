---
title: Uygulamalarda Abel grupları
source: content/A3-groups/08-abelian-groups/06-fab-applications.md
source_hash: "6a7772a1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

7 modülünde her tersinir eleman 3'ün bir kuvvetidir:
$$ 3^1 = 3, \quad 3^2 = 2, \quad 3^3 = 6, \quad 3^4 = 4, \quad 3^5 = 5, \quad 3^6 = 1 \pmod 7 . $$
Demek ki $U(7)$, mertebesi 6 olan bir devirli gruptur. 8 modülünde her $u$ tersinir elemanı için $u^2 = 1$ olur, çünkü $1^2 = 1$, $3^2 = 9$, $5^2 = 25$ ve $7^2 = 49$ sayılarının hepsi 8 modülünde $1$'e denktir. Demek ki $U(8)$ devirli değildir ve $U(8) \cong \mathbb{Z}/2 \times \mathbb{Z}/2$ olur. Bu kısım her $U(n)$ grubunun yapısını bulur. Ana araç, elemanların mertebelerinin en büyüğüdür.

## Üs

::: definition def:fab-exponent (Üs)
Sonlu bir $G$ grubunda her $g \in G$ için $g^m = e$ olacak biçimdeki en küçük $m \geq 1$ tam sayısına $G$'nin **üs**sü (exponent) denir. Toplamsal yazımda koşul $mg = 0$ biçimindedir.
:::

::: lean def:fab-exponent
:::

Üs, elemanların mertebelerinin en küçük ortak katıdır, çünkü ancak ve ancak $g$'nin mertebesi $m$'yi bölüyorsa $g^m = e$ olur (@prop:grp-order-divides). Lagrange teoremine göre (@thm:cos-lagrange) her mertebe $|G|$'yi böler, bu yüzden üs de $|G|$'yi böler. $S_3$'ün üssü $\operatorname{lcm}(1, 2, 3) = 6 = |S_3|$ olur, ama $S_3$'te mertebesi 6 olan bir eleman yoktur. Değişmeli gruplarda bu durum olmaz.

::: proposition prop:fab-exponent-element (Üs bir mertebedir)
$G$, değişmez çarpanları $d_1 \mid \dots \mid d_t$ olan sonlu bir değişmeli grup olsun. O zaman $G$'nin üssü $d_t$'dir ve $G$'de mertebesi $d_t$ olan bir eleman vardır. Dolayısıyla $G$ ancak ve ancak üssü $|G|$ ise devirlidir.
:::

::: proof
$G = \mathbb{Z}/d_1 \times \dots \times \mathbb{Z}/d_t$ yazalım. Her $d_i$, $d_t$'yi böler, bu yüzden her $g$ için $d_t g = 0$ olur ve üs $d_t$'yi böler. $(0, \dots, 0, 1)$ elemanının mertebesi $d_t$'dir, dolayısıyla üs $d_t$'dir. Grup, mertebesi $|G|$ olan bir elemanı varsa, yani $d_t = |G|$ ise devirlidir.
:::

::: lean prop:fab-exponent-element
:::

@exr:fab-exponent-element yapı teoremini kullanmayan ikinci bir ispat verir.

## Bir cisimdeki tersinir elemanların sonlu grupları

Bir $p$ asalı için $U(p)$ grupları, $\mathbb{Z}/p$ cisminin sıfırdan farklı elemanlarının çarpma altındaki grubudur. Bir $F$ cismi üzerindeki polinomlar hakkında bir olgu kullanırız: katsayıları $F$'de olan ve derecesi $e \geq 1$ olan bir polinomun $F$'de en çok $e$ kökü vardır.

::: proposition prop:fab-field-cyclic (Bir cismin sonlu alt grupları devirlidir)
$F$ bir cisim olsun ve $H$, $F$'nin sıfırdan farklı elemanlarının çarpma altındaki $F^\times$ grubunun sonlu bir alt grubu olsun. O zaman $H$ devirlidir. Özel olarak her $p$ asalı için $U(p)$ devirlidir.
:::

::: proof
$H$ değişmeli bir gruptur. Üssü $e$ olsun. Her $h \in H$ için $h^e = 1$ olur, yani $h$, $x^e - 1$ polinomunun bir köküdür. Bu polinomun en çok $e$ kökü vardır, bu yüzden $|H| \leq e$ olur. $e$, $|H|$'yi böldüğü için $e = |H|$ elde ederiz ve @prop:fab-exponent-element gereğince $H$ devirlidir.
:::

::: lean prop:fab-field-cyclic
:::

$U(p)$'nin bir üretecine $p$ modülünde bir *ilkel kök* denir. İspat bir ilkel kökün var olduğunu gösterir ama onu bulmaz. Uygulamada sırayla $2, 3, \dots$ denenir: ancak ve ancak $p - 1$'i bölen her $q$ asalı için $a^{(p-1)/q} \neq 1$ ise $a$ bir ilkel köktür. $p = 7$ için asallar $2$ ve $3$'tür; $3^3 = 6$ ve $3^2 = 2$ olduğundan $3$ bir ilkel köktür, başta gördüğümüz gibi. $2$ ilkel kök değildir, çünkü $2^3 = 1$.

## Tersinir elemanlar grupları

@cor:sdp-units-crt gereğince, $n = 2^a p_1^{a_1} \cdots p_k^{a_k}$ ve $p_i$'ler tek sayı olan, birbirinden farklı asallar ise
$$ U(n) \cong U(2^a) \times U(p_1^{a_1}) \times \dots \times U(p_k^{a_k}) . $$
Bu yüzden asal kuvvetler için $U(p^k)$'yi bulmak yeterlidir. $U(p^k)$ grubunun $\varphi(p^k) = p^{k-1}(p - 1)$ elemanı vardır (@def:euler-phi).

::: proposition prop:fab-units-structure (Bir asal kuvveti modülünde tersinir elemanlar grupları)
1. $p$ tek sayı olan bir asal ve $k \geq 1$ ise $U(p^k)$, mertebesi $p^{k-1}(p - 1)$ olan bir devirli gruptur.
2. $U(2)$ aşikârdır ve $U(4) \cong \mathbb{Z}/2$ olur. $k \geq 3$ için
   $$ U(2^k) = \langle -1 \rangle \times \langle 5 \rangle \cong \mathbb{Z}/2 \times \mathbb{Z}/2^{k-2} . $$
:::

::: lean prop:fab-units-structure
:::

1\. maddenin ispatı $1 + p$'nin mertebesine ihtiyaç duyar.

::: lemma lem:fab-one-plus-p ($1 + p$'nin kuvvetleri)
$p$ tek sayı olan bir asal olsun. Her $j \geq 0$ için
$$ (1 + p)^{p^j} \equiv 1 + p^{j+1} \pmod{p^{j+2}} . $$
:::

::: proof
$j = 0$ için iki taraf da $1 + p$'dir. $(1 + p)^{p^j} = 1 + p^{j+1} u$ ve $u \equiv 1 \pmod p$ olsun. İki tarafın $p$. kuvvetini binom teoremiyle alalım:
$$ (1 + p^{j+1} u)^p = 1 + p \cdot p^{j+1} u + \binom{p}{2} p^{2j+2} u^2 + \dots + p^{p(j+1)} u^p . $$
$p$ tek sayı olduğu için $p$, $\binom{p}{2} = p(p-1)/2$'yi böler, bu yüzden üçüncü terim $p^{2j+3}$ ile bölünür. Sonraki terimler $p^{3j+3}$ ile bölünür. İki üs de en az $j + 3$'tür. Böylece kuvvet $p^{j+3}$ modülünde $1 + p^{j+2} u$ olur ve $u \equiv 1 \pmod p$ olduğundan $p^{j+2} u \equiv p^{j+2}$ olur ($p^{j+3}$ modülünde).
:::

::: lean lem:fab-one-plus-p
:::

::: proof
@prop:fab-units-structure ispatı. 1. madde. $k = 1$ ise bu, @prop:fab-field-cyclic önermesidir. $k \geq 2$ olsun. @lem:fab-one-plus-p gereğince $j = k - 1$ için $(1 + p)^{p^{k-1}} \equiv 1 \pmod{p^k}$ olur, $j = k - 2$ için ise $(1 + p)^{p^{k-2}} \equiv 1 + p^{k-1} \not\equiv 1 \pmod{p^k}$ olur. Demek ki $U(p^k)$'da $1 + p$'nin mertebesi $p^{k-1}$'i böler ve $p^{k-2}$'yi bölmez. Mertebe $p^{k-1}$'dir.

$g$, $p$ modülünde bir ilkel kök olsun ve $m$, $g$'nin $U(p^k)$'daki mertebesi olsun. $g^m \equiv 1 \pmod{p^k}$ ise $p$ modülünde de aynı olur, bu yüzden $p - 1$, $m$'yi böler. @prop:grp-order-of-power gereğince $h = g^{m/(p-1)}$ elemanının $U(p^k)$'daki mertebesi $p - 1$'dir. $h$ ve $1 + p$ elemanlarının mertebeleri olan $p - 1$ ve $p^{k-1}$ aralarında asaldır ve $U(p^k)$ değişmelidir, bu yüzden $h(1 + p)$ elemanının mertebesi $p^{k-1}(p - 1)$ olur (@prop:sdp-order-lcm). Bu sayı $|U(p^k)|$'dır, dolayısıyla $U(p^k)$ devirlidir.

2\. madde. $U(2) = \{1\}$ ve $U(4) = \{1, 3\}$. $k \geq 3$ için @exr:fab-units-two, $5$'in $2^k$ modülünde mertebesinin $2^{k-2}$ olduğunu gösterir. $5$'in her kuvveti 4 modülünde $1$'e denktir ve $2^k$ modülündeki kalanlardan 4 modülünde $1$'e denk olan tam olarak $2^{k-2}$ tane vardır. Demek ki $\langle 5 \rangle$ bu kalanların kümesidir. $-1$ tersinir elemanı 4 modülünde $3$'e denktir, bu yüzden $\langle -1 \rangle \cap \langle 5 \rangle = \{1\}$ olur. İki alt grubun $2 \cdot 2^{k-2} = 2^{k-1} = |U(2^k)|$ çarpımı vardır ve $U(2^k)$ değişmelidir. @thm:sdp-internal-direct gereğince $U(2^k)$ bunların iç direkt çarpımıdır.
:::

::: corollary cor:fab-units-cyclic ($U(n)$ ne zaman devirlidir?)
$p$ tek sayı olan bir asal ve $k \geq 1$ olmak üzere, $U(n)$ grubu ancak ve ancak $n$; $1$, $2$, $4$, $p^k$ ya da $2p^k$ ise devirlidir.
:::

::: proof
Bu $n$ değerleri için grup, @prop:fab-units-structure gereğince devirlidir, çünkü $U(2p^k) \cong U(2) \times U(p^k) \cong U(p^k)$. Devirli bir grupta mertebesi 2 olan en çok bir eleman vardır. $n$ listede yoksa ya $8$, $n$'yi böler ya da $n = m_1 m_2$ olur ve $m_1, m_2 \geq 3$ aralarında asaldır. İlk durumda $a \geq 3$ için $U(2^a)$ bir çarpandır ve mertebesi 2 olan üç elemanı vardır. İkinci durumda $U(n) \cong U(m_1) \times U(m_2)$ olur ve $m_i \geq 3$ olduğundan $-1$ her çarpanda mertebesi 2 olan bir elemandır. $x$ ve $y$'nin mertebesi 2 ise çarpımda $(x, 1)$, $(1, y)$ ve $(x, y)$ mertebesi 2 olan üç elemandır. Her iki durumda da $U(n)$ devirli değildir.
:::

::: lean cor:fab-units-cyclic
:::

@fig:fab-units, $U(n)$'nin devirli olduğu $n \leq 60$ sayılarını gölgeler. $n$ büyüdükçe bu sayılar seyrelir, çünkü büyük $n$'lerin çoğu, ikisi de en az 3 olan iki aralarında asal çarpanın çarpımıdır.

::: figure fig:fab-units {fig=a3-fab-units width=0.8}
$n \leq 60$ sayıları. $U(n)$ devirli olduğunda, yani $n$; $1$, $2$, $4$, $p^k$ ya da tek sayı olan bir $p$ asalı için $2p^k$ olduğunda, $n$'nin hücresi gölgelidir.
:::

::: example ex:fab-units (Tersinir elemanlar grupları)
1. $U(72) \cong U(8) \times U(9) \cong (\mathbb{Z}/2 \times \mathbb{Z}/2) \times \mathbb{Z}/6$. Elemanter bölenler $2, 2, 2, 3$, değişmez çarpanlar $2, 2, 6$ ve üs $6$'dır. Demek ki 72 ile aralarında asal her $u$ için $u^6 \equiv 1 \pmod{72}$ olur ve bu, Euler teoremi $u^{24} \equiv 1$'den daha keskindir.
2. $U(100) \cong U(4) \times U(25) \cong \mathbb{Z}/2 \times \mathbb{Z}/20$ ve üs 20'dir. Demek ki 10 ile aralarında asal her $u$ için $u^{20} \equiv 1 \pmod{100}$ olur ve $u^{20}$'nin son iki basamağı $01$'dir.
3. $U(54) \cong U(2) \times U(27)$, mertebesi 18 olan bir devirli gruptur. $5$'in bu grubu ürettiği kontrol edilebilir.
:::

Euler teoremi (@prop:euler-theorem) $u^{\varphi(n)} \equiv 1 \pmod n$ der. Örnekler, çoğu zaman $\varphi(n)$'den çok daha küçük olan $U(n)$'nin üssünün de işe yaradığını gösterir. $U(n)$'nin üssüne $n$'nin Carmichael fonksiyonu denir.

::: check chk:fab-applications
1. $\mathbb{Z}/4 \times \mathbb{Z}/6 \times \mathbb{Z}/10$ grubunun üssünü ve bu mertebede bir eleman bulun.
2. $2$'nin 11 modülünde bir ilkel kök olduğunu gösterin.
3. $U(45)$ ve $U(50)$ gruplarını devirli grupların çarpımı olarak yazın ve hangisinin devirli olduğuna karar verin.
:::
