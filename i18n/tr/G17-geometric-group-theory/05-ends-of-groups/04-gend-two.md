---
title: "İki uç"
source: content/G17-geometric-group-theory/05-ends-of-groups/04-gend-two.md
source_hash: "73f284df"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki uçlu bir grup $\mathbb{Z}$'yi sonlu indeksle içerir. Bunu ispatlamak için Cayley çizgesinin bir yarısını kendi içine iteriz (@fig:gend-two).

::: figure fig:gend-two {fig=g17-gend-two width=0.95}
İki yönde uzun olan bir Cayley çizgesi. $A$ kümesi, sonlu $K$ kümesinin sağındaki kısımdır. $g$ elemanı $K$'yi $A$'nın içine taşır, bu yüzden $gA$, $A$'nın bir öz alt kümesidir. $F = A \setminus gA$ kısmı sonludur ve $g^nF$ ötelemeleri grubu döşer.
:::

::: theorem thm:gend-two (İki uçlu gruplar)
$G$ sonlu üreteçli bir grup olsun. Aşağıdakiler denktir.

1. $G$'nin iki ucu vardır.
2. $G$'nin sonlu indeksli bir sonsuz devirli alt grubu vardır.
3. $G$'nin öyle bir sonlu normal alt grubu $N$ vardır ki $G/N$, $\mathbb{Z}$'ye veya $\mathbb{Z}/2 * \mathbb{Z}/2$'ye izomorftur.
:::

::: proof
*2'den 1'e.* @prop:qiso-first gereğince $G$ grubu, iki ucu olan $\mathbb{Z}$'ye kuazi izometriktir. @thm:gend-invariant sonucunu kullanın.

*3'ten 1'e.* $G$ grubu $G/N$'ye kuazi izometriktir. $c$ ve $c'$, $\mathbb{Z}/2 * \mathbb{Z}/2$'nin iki çarpanını üretiyorsa her eleman, $n \in \mathbb{Z}$ olmak üzere $(cc')^n$ veya $(cc')^nc$ biçimindedir. Demek ki $\langle cc' \rangle$, indeksi $2$ olan sonsuz devirli bir gruptur ve $G/N$ her iki durumda da madde 2'deki özelliği taşır.

*1 için hazırlık.* $X$, $G$'nin iki ucu $\varepsilon^+$ ve $\varepsilon^-$ olan bir Cayley çizgesi olsun. Bir $A \subseteq G$ kümesi için $A^* = G \setminus A$ yazarız; $A$ ve $B$ yalnızca sonlu sayıda elemanda farklıysa $A \sim B$ yazarız. $A$ ile $A^*$ arasında sonlu sayıda ayrıt bulunan $A$ kümelerini ele alırız. Böyle bir küme ve bir $\varepsilon$ ucu için, bu ayrıtların bütün uç noktalarını içeren sonlu bir $K$ alın. O zaman $\varepsilon(K)$, $A$'nın veya $A^*$'ın içindedir ve $\varepsilon$ ucunun $A$'da veya $A^*$'da olduğunu söyleriz. Daha büyük bir $K$ aynı cevabı verir. $A$ ve $B$'nin aynı uçları içeren böyle iki küme olduğunu varsayalım. Her ikisi için de işe yarayan sonlu bir $K$ seçin ve $\varepsilon^+(K) \neq \varepsilon^-(K)$ olsun. O zaman $X \setminus K$'nin iki sonsuz bileşeni ve sonlu sayıda sonlu bileşeni vardır; sonsuz bileşenler $A$ ile $B$'nin simetrik farkından ayrıktır. Demek ki $A \sim B$.

Şimdi $1 \in K$ ve $\varepsilon^+(K) \neq \varepsilon^-(K)$ olan sonlu bağlantılı bir $K$ kümesi seçin ve $A = \varepsilon^+(K)$ olsun. $A$'dan çıkan her ayrıt $K$'de biter, bu yüzden bunlardan sonlu sayıda vardır. $h\varepsilon^+ = \varepsilon^+$ olan $h$ elemanları, indeksi $1$ veya $2$ olan bir $H$ alt grubu oluşturur. $h \in H$ için $hA$ ve $A$ kümeleri aynı $\varepsilon^+$ ucunu içerir, bu yüzden $hA \sim A$.

*1'den 2'ye.* Önce $gA \subsetneq A$ olan bir $g \in H$ buluruz. $A \cap H$ kümesi sonsuzdur. Bu, $H = G$ için açıktır. Aksi durumda $x \in G \setminus H$ seçin. $K$'ye uzaklığı $|x|$'ten fazla olan sonsuz sayıdaki $y \in A$ için ya $y$ ya da $yx^{-1}$, $H$'dedir. $d(y, yx^{-1}) = |x|$ olduğundan $y$'den $yx^{-1}$'e giden bir en kısa yol $K$'den kaçınır, bu yüzden $yx^{-1} \in A$. Demek ki @lem:gend-translates gereğince $gK \subseteq A$ olan bir $g \in A \cap H$ vardır. O zaman $gA$, $X \setminus gK$'nin $g\varepsilon^+ = \varepsilon^+$ ucuna ait bileşenidir. $K \cup \varepsilon^-(K)$ kümesi bağlantılıdır ve $gK$'den ayrıktır, bu yüzden $\varepsilon^-$ ucuna ait bileşenin içindedir. Demek ki $gA$, $K$'den ayrıktır. $gA \cup gK$ kümesi bağlantılıdır, $K$'den ayrıktır ve $gK \subseteq A$ kümesini içerir. Demek ki $A$'nın içindedir ve $gA \subsetneq A$.

$F = A \setminus gA$ kümesi sonludur ve boş değildir. $\cdots \subsetneq g^2A \subsetneq gA \subsetneq A \subsetneq g^{-1}A \subsetneq \cdots$ olduğundan $g$'nin mertebesi sonsuzdur. $\bigcap_{n \geq 0} g^nA$ kümesinin boş olduğunu iddia ediyoruz. $x$, $n \geq 0$ olan bütün $g^nA$ kümelerinde olsun ve $y \in A^*$ olsun. $x$'ten $y$'ye giden bir yol, her $n \geq 0$ için $g^nA$'dan çıkan bir ayrıt içerir. Demek ki yolun bir $e$ ayrıtı sonsuz sayıda $n$ için $g^nA$'dan çıkar ve o zaman $g^{-n}e$, $A$'dan çıkar. Böyle ayrıtlardan yalnızca sonlu sayıda vardır, bu yüzden sonsuz sayıda $n$ ve sabit bir $m$ için $g^{-n}e = g^{-m}e$ olur. Ama bir ayrıtı koruyan bir eleman, ayrıtın iki uç noktasını permüte eder ve $G$ köşeler üzerinde serbest etki eder. Demek ki en çok iki eleman $e$'yi korur; bu bir çelişkidir. Aynı şekilde, bütün $g^{-n}A$ kümelerinin dışındaki bir noktadan $A$'nın bir noktasına giden bir yol, $\bigcup_{n \geq 0} g^{-n}A = G$ olduğunu gösterir. Demek ki her $x \in G$ için $x \in g^nA$ olan bir en büyük $n \in \mathbb{Z}$ vardır ve o zaman $x \in g^nF$. Buna göre şu elde edilir:
$$ G = \bigcup_{n \in \mathbb{Z}} g^nF . $$ {#eq:gend-tiles}
$G$, $f \in F$ olmak üzere $\langle g \rangle f$ yan kümelerinin birleşimidir ve $\langle g \rangle$ sonlu indekslidir.

*1'den 3'e.* $P \sim Q$ kümeleri için $[P : Q] = |P \setminus Q| - |Q \setminus P|$ olsun. $P \sim Q \sim R$ ise şunlar geçerlidir:
$$ [P : Q] + [Q : R] = [P : R] , \qquad [Q : P] = -[P : Q] , \qquad [P^* : Q^*] = -[P : Q] , $$ {#eq:gend-index}
bunu her noktanın katkısına bakarak görürsünüz. Ayrıca $h \in G$ için $[hP : hQ] = [P : Q]$. $h \in H$ için $\varphi(h) = [A : hA]$ olsun. O zaman $\varphi(hh') = [A : hA] + [hA : hh'A] = \varphi(h) + \varphi(h')$, bu yüzden $\varphi \colon H \to \mathbb{Z}$ bir homomorfizmadır ve $\varphi(g) = |F| > 0$. $N$ bunun çekirdeği olsun. O zaman $H/N \cong \mathbb{Z}$. $n \neq 0$ olan hiçbir $g^n$ kuvveti $N$'de değildir, bu yüzden $N$'nin farklı elemanları $\langle g \rangle$'nin farklı yan kümelerindedir. Sonlu sayıda yan küme vardır, bu yüzden $N$ sonludur. $H$'nin sonlu mertebeli her elemanı $N$'dedir, çünkü $\mathbb{Z}$'nin $0$ dışında sonlu mertebeli elemanı yoktur. Demek ki $N$, $H$'nin sonlu mertebeli bütün elemanlarının kümesidir. $H$ alt grubu $G$'de normaldir, bu yüzden $N$ de $G$'de normaldir. $G = H$ için ispat tamamdır.

$G \neq H$ ve $x \in G \setminus H$ olsun. O zaman $x$ iki ucu değiş tokuş eder, bu yüzden $xA \sim A^*$. $h \in H$, $P = xA$ ve $k = xhx^{-1} \in H$ olsun. $kP = xhA$, bu yüzden $[P : kP] = \varphi(h)$. @eq:gend-index eşitliklerinden ve $P \sim A^*$ bağıntısından şunu elde ederiz:
$$ [P : kP] = [P : A^*] + [A^* : kA^*] + [kA^* : kP] = [A^* : kA^*] = -\varphi(k) . $$
Demek ki $\varphi(xhx^{-1}) = -\varphi(h)$. $\bar x$, $x$'in $G/N$'deki görüntüsü olsun ve $t$, $H/N \cong \mathbb{Z}$ grubunu üretsin. O zaman $\bar x t \bar x^{-1} = t^{-1}$. $\bar x^2$ elemanı $H/N$'dedir, bu yüzden bir $t^m$ kuvvetidir. Bu eleman $\bar x$ ile değişmelidir, bu yüzden $t^m = \bar x t^m \bar x^{-1} = t^{-m}$ ve $m = 0$. Demek ki $\bar x^2 = 1$ ve $(t\bar x)^2 = t (\bar x t \bar x^{-1}) \bar x^2 = 1$. Buna göre $\mathbb{Z}/2 * \mathbb{Z}/2$'den $G/N$'ye, $c \mapsto t\bar x$ ve $c' \mapsto \bar x$ olan bir homomorfizma vardır. Bu homomorfizma $(cc')^n$'yi $t^n$'ye, $(cc')^nc$'yi de $t^{n+1} \bar x$'e gönderir. Bu elemanlar birbirinden farklıdır ve $G/N$'nin tamamını oluşturur, bu yüzden homomorfizma bir izomorfizmadır.
:::

İspat, iki durumun birbirinden nasıl ayırt edileceğini gösterir: $G/N \cong \mathbb{Z}$ olması ancak ve ancak $G$ her iki ucu da sabit bırakıyorsa doğrudur.

::: example ex:gend-two (İki uçlu üç grup)
$\mathbb{Z} \times \mathbb{Z}/2$ için $N$ alt grubu $\mathbb{Z}/2$ çarpanıdır. @exr:qiso-dihedral alıştırmasındaki sonsuz dihedral grup $D_\infty$, $x \mapsto -x$ ve $x \mapsto 1 - x$ yansımaları ile üretilir. Bu grup $\mathbb{Z}/2 * \mathbb{Z}/2$'ye izomorftur ve burada $N$ aşikârdır. İki ucu vardır ama $\mathbb{Z}$'ye izomorf değildir ve her yansıma uçları değiş tokuş eder. $\langle a, t \mid a^3 = 1, tat^{-1} = a^{-1} \rangle$ grubunda $N = \langle a \rangle$ alt grubunun bölümü $\mathbb{Z}$'dir. Grup $\mathbb{Z} \times \mathbb{Z}/3$'e izomorf değildir, çünkü $a$ ile $t$ değişmeli değildir.
:::

::: check chk:gend-two
1. $G = \mathbb{Z} \times \mathbb{Z}/2$ ve $A = \{ (n, i) : n \geq 1 \}$ olsun. $h = (5, 1)$ için $\varphi(h)$ değerini hesaplayın.
2. $G = D_\infty$ için $H$ hangi alt gruptur ve $\varphi$ onun üzerinde nedir?
3. İki uçlu bir grup $\mathbb{Z}/2 \times \mathbb{Z}/2 \times \mathbb{Z}/2$'yi içerebilir mi? $\mathbb{Z}^2$'yi içerebilir mi?
:::
