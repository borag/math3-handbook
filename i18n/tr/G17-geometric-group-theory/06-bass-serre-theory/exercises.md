---
title: Alıştırmalar
source: content/G17-geometric-group-theory/06-bass-serre-theory/exercises.md
source_hash: "0e00f750"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:bsth-circle {level=1}
$n \in \mathbb{Z}$, doğru üzerinde $x \mapsto x + 3n$ ile etki etsin. Bölüm çizgesini betimleyin ve @eq:bsth-rank eşitliğini kontrol edin.
:::

::: exercise exr:bsth-five-letters {level=1}
$su^5s^3u^{-2}su^3sus$ kelimesinin $\mathbb{Z}/2 * \mathbb{Z}/3 = \langle s, u \mid s^2, u^3 \rangle$ içindeki normal biçimini ve tersinin normal biçimini bulun.
:::

::: exercise exr:bsth-valences {level=1}
$\mathbb{Z}/4 *_{\mathbb{Z}/2} \mathbb{Z}/6$ grubunun ağacında hangi köşe dereceleri vardır? Hangi birleştirilmiş serbest çarpımlar için ağaç bir doğrudur?
:::

::: exercise exr:bsth-fa-quotient {level=1}
FA özelliğine sahip bir grubun her bölümünün FA özelliğine sahip olduğunu gösterin.
:::

::: exercise exr:bsth-free-in-amalgam {level=2}
$[A : C] \geq 2$ ve $[B : C] \geq 3$ olsun. $A *_C B$ grubunun rankı $2$ olan bir serbest grup içerdiğini gösterin. Bir $a \in A \setminus C$ elemanıyla ve $bC \neq b'C$ koşulunu sağlayan $b, b' \in B \setminus C$ elemanlarıyla başlayın.
:::

::: exercise exr:bsth-centre {level=2}
$C \neq A$ ve $C \neq B$ olsun. $A *_C B$ grubunun merkezinin $C$ içinde kaldığını gösterin.
:::

::: exercise exr:bsth-trefoil {level=2}
Yonca grubu $\langle a, b \mid a^2 = b^3 \rangle$ için merkezin sonsuz devirli olduğunu gösterin.
:::

::: exercise exr:bsth-hnn-torsion {level=2}
Bir HNN genişlemesinin sonlu mertebeli her elemanının taban grubunun bir elemanına eşlenik olduğunu, Britton lemmasıyla ve ağacı kullanmadan gösterin.
:::

::: exercise exr:bsth-bs-finite {level=3}
$BS(m, n)$ grubunun ancak $|m| = 1$, $|n| = 1$ veya $|m| = |n|$ ise rezidüel sonlu olabileceğini gösterin. $\langle a^m \rangle$ ve $\langle a^n \rangle$ alt gruplarını sonlu bir bölümde karşılaştırın.
:::

::: exercise exr:bsth-fa-amalgam {level=3}
$H$, $A *_C B$ grubunun FA özelliğine sahip bir alt grubu olsun. $H$'nin $A$'nın veya $B$'nin bir eşleniği içinde kaldığını gösterin. Buradan $SL(3, \mathbb{Z})$ grubundan $SL(2, \mathbb{Z})$ grubuna giden her homomorfizmanın aşikâr olduğu sonucunu çıkarın.
:::

::: exercise exr:bsth-area {level=3}
$[t^nat^{-n}, a]$ kelimesinin $BS(1, 2)$ içindeki alanının $2^{n+1} - 2$ olduğunu gösterin. Alt sınır için her $g$'de, bir kelimenin $g$'den $ga$'ya giden ayrıttan kaç kez geçtiğini sayın ve hesabı $\mathbb{Z}[G]$ tutsun.
:::

::: exercise exr:bsth-two-generators {level=4 source=higmanneumann1949}
Her sayılabilir grubun, iki üreteçli bir grubun alt grubu olduğunu gösterin.
:::

::: exercise exr:bsth-random-matrices {level=2 compute=true}
$200$ tane rastgele $SL(2, \mathbb{Z})$ matrisini $S$ ve $U$ cinsinden kelimeler olarak yazın ve kelimeleri kontrol edin. Bu kelimeler ne kadar uzundur?
:::

::: exercise exr:bsth-lean-orders {level=2 lean=true}
@thm:bsth-sl2 içindeki $S$ ve $U$ matrislerinin $S^2 = U^3 = -I$ eşitliğini sağladığını ve mertebelerinin $4$ ve $6$ olduğunu Lean'de ispatlayın.
:::

## Konuşalım

1. Bir ağaç üzerinde etki eden bir grubu anlamanın, bir ızgara üzerinde etki eden bir grubu anlamaktan neden daha kolay olduğunu formül kullanmadan açıklayın.
2. $BS(2, 3)$ içindeki bir kelime, bir ağaçta bir yürüyüştür. Bir kıstırma yürüyen kişiye nasıl görünür ve uzun bir yürüyüş neden ancak bir kıstırma varsa başlangıçta bitebilir?
