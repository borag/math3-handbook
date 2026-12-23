---
title: "Simetriden tasarımlar"
source: content/D5-coding-theory/11-assmus-mattson/03-asm-transitive.md
source_hash: "e89d72a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir kodun yeterince simetrisi varsa, $t$ konumlu bütün kümeler aynı görünür ve hiçbir sayım yapmadan tasarımlar elde ederiz.

::: theorem thm:asm-transitive (Bir gruptan tasarımlar)
$C$, $\mathbb{F}_q$ üzerinde uzunluğu $n$ olan bir doğrusal kod ve $G$, $n$ konumun $C$'yi kendisinin üzerine gönderen permütasyonlarından oluşan bir grup olsun. $1 \le t \le n$ olsun ve konumların $t$ elemanlı her $T$ ve $T'$ alt kümesi için bir $g \in G$'nin $T$'yi $T'$'nün üzerine gönderdiğini varsayın. O zaman $C$'nin ağırlığı $w$ olan bir kelimesinin bulunduğu her $w \ge t$ için, ağırlığı $w$ olan kelimelerin destekleri bir $t$-tasarımı oluşturur.
:::

::: proof
Bir $g \in G$ permütasyonu, bir kelimenin harflerini başka konumlara taşır ve onları değiştirmez. Demek ki ağırlığı $w$ olan bir $c$ kod kelimesini, ağırlığı $w$ ve desteği $g(\operatorname{supp}(c))$ olan bir kod kelimesine gönderir. Demek ki $g$, ağırlığı $w$ olan kelimelerin desteklerinin $\mathcal{S}$ kümesine bir permütasyon uygular, çünkü $g^{-1}$ tersi de aynısını yapar.

$g(T) = T'$ olsun. Bir $B \in \mathcal{S}$ kümesi, ancak ve ancak $g(B)$, $T'$'yü içeriyorsa $T$'yi içerir. Demek ki $T$ ve $T'$, $\mathcal{S}$'nin aynı $\lambda$ sayıda üyesinde bulunur. $\mathcal{S}$ boş olmadığı ve $w \ge t$ olduğu için $t$ elemanlı en az bir alt küme, $\mathcal{S}$'nin bir üyesinde bulunur. Demek ki $\lambda \ge 1$.
:::

::: lean thm:asm-transitive
:::

A3'ün sözleriyle, $G$ grubu $t$ elemanlı alt kümeler üzerinde etki eder ve varsayım bunların bir tek [[orbit|yörünge]] oluşturduğunu söyler. Sıradaki örneğin gösterdiği gibi, $T$'deki noktaların sırasının bir rolü yoktur.

@ex:cycc-seven örneğindeki $[7, 4]$ kodunun, konumları 7 modülünde $0, 1, \dots, 6$ olan devirli biçimini ele alın. @prop:cycc-multiplier gereğince $i \mapsto i + 1$ kaydırması ve $i \mapsto 2i$ iki katına çıkarma dönüşümü onu kendisinin üzerine gönderir ve birlikte $7 \cdot 3 = 21$ permütasyonluk bir grup üretirler.

::: proposition prop:asm-hamming-designs (Hamming kodundaki tasarımlar)
1. $a \in \{1, 2, 4\}$ ve $c \in \mathbb{Z}/7$ olan 21 tane $i \mapsto ai + c$ dönüşümünün grubu, 7 modülündeki her konum ikilisini başka her ikilinin üzerine gönderebilir.
2. Devirli $[7, 4]$ kodunun ağırlığı 3, 4 ve 7 olan kelimelerinin destekleri, $\lambda = 1$, $2$ ve $1$ ile 2-tasarımları oluşturur.
:::

::: proof
1. İki $x \ne y$ konumunun farkı $\pm 1, \pm 2, \pm 3$'ten biridir; işaret $x$ ile $y$'nin sırasına bağlıdır. İki katına çıkarma, farkı $\pm 1$ olan ikilileri farkı $\pm 2$ olanlara, bunları da farkı $\pm 4 = \mp 3$ olanlara gönderir. Demek ki bir $i \mapsto ai$ dönüşümü $\{x, y\}$'yi bir $\{z, z + 1\}$ ikilisine gönderir ve bir kaydırma bu ikiliyi $\{0, 1\}$'e gönderir. $g$ bir ikiliyi $\{0, 1\}$'e gönderiyorsa ve $h$ bunu başka bir ikili için yapıyorsa, $h^{-1} g$ birinci ikiliyi ikinciye gönderir.

2. @thm:asm-transitive gereğince destekler 2-tasarımları oluşturur. Kod Hamming koduna denktir, dolayısıyla ağırlığı $3, 4, 7$ olan $7, 7, 1$ kelime vardır. $s = 0$ ve $t = 2$ ile @eq:asm-lambda-s gereğince $\lambda = b \binom{w}{2} / \binom{7}{2}$'dir. Bu, $7 \cdot 3/21$, $7 \cdot 6/21$ ve $21/21$'dir.
:::

::: lean prop:asm-hamming-designs
:::

Burada kaydırmalar yetmez: ikililer üzerinde, $\pm 1, \pm 2, \pm 3$ farklarının her biri için bir tane olmak üzere, üç yörüngeleri vardır. Ayrıca 21 dönüşüm, 42 sıralı ikilinin her birini başka her birine taşıyamaz.

@ex:lcod-aut-hamming örneğinde bir programın bulduğu gibi, otomorfizma grubunun tamamının 168 elemanı vardır. Ama bu grup bir doğruyu, doğru olmayan üç noktalı bir kümeye gönderemez. Demek ki 3 elemanlı alt kümeler üzerinde geçişli değildir ve doğrular bir 3-tasarımı değildir.

$\mathcal{G}_{24}$ için bu yöntem daha zordur. Kısım 6.7, kodu kendisinin üzerine gönderen 6072 permütasyonluk bir grup verir. Beş konumlu 42 504 küme vardır ve bir yörüngenin en çok grup kadar elemanı vardır (@thm:act-orbit-stabilizer). Demek ki bu grup $t = 5$ için fazla küçüktür. Grubun tamamı yeterince büyüktür, ama önce onun daha çok elemanını bulmak gerekir. Sonraki kısım hiçbir gruba ihtiyaç duymaz.

::: check chk:asm-transitive
1. Uzunluğu 15 olan bir devirli kodun ağırlığı 5 olan bir kelimesi vardır. Kaydırmaların grubuyla @thm:asm-transitive gereğince, ağırlığı 5 olan kelimelerin destekleri hangi $t$ için bir $t$-tasarımı oluşturur?
2. Teoremde ispat $w \ge t$ olduğunu nerede kullanır?
3. Yalnızca birim permütasyonu içeren grubu alın. $1 \le t \le n$ olan hangi $t$'ler için varsayımı sağlar?
:::
