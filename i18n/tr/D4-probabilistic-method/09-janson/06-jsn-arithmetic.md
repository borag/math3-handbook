---
title: "Rastgele tam sayı kümeleri"
source: content/D4-probabilistic-method/09-janson/06-jsn-arithmetic.md
source_hash: "25a11157"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Janson'ın ortamı sonlu bir kümenin rastgele bir alt kümesini gerektirir ve bu kümenin bir çizgenin ayrıtlarından oluşması gerekmez. Burada $[n]$'nin rastgele bir alt kümesidir ve olaylar onun $3$ terimli aritmetik dizileridir. Üssün mertebesi, @prop:jsn-triangle-free önermesindeki üçgenler için olduğu gibi, $p = n^{-1/2}$'de değişir.

## 3 uzunluğundaki diziler

$[n]$ içindeki $3$ terimli bir dizi, $d \ge 1$ olan bir $\{a, a + d, a + 2d\} \subseteq [n]$ kümesidir. $N_3$ bunların sayısı olsun. Sabit bir $d$ için bunlardan $n - 2d$ tane vardır, dolayısıyla
$$ N_3 = \sum_{d \ge 1, \; 2d < n} (n - 2d) = \begin{cases} n(n - 2)/4 & \text{çift sayı olan her } n , \\ (n - 1)^2/4 & \text{tek sayı olan her } n , \end{cases} $$
ve $n \ge 4$ için $n^2/8 \le N_3 \le n^2/4$'tür. $R$, $[n]$'nin her sayıyı $p$ olasılıkla, birbirinden bağımsız olarak içeren rastgele alt kümesi olsun. Her $P$ dizisi için $A_P$, $P \subseteq R$ olayı olsun. O zaman $\mu = N_3 \, p^3$'tür.

İki dizi, bir ya da iki ortak sayıları olduğunda bağımlıdır; o zaman birleşimlerinin sırasıyla $5$ ya da $4$ sayısı vardır. Bir $x$ sayısı en çok $n - 1$ dizide bulunur: bunların en çok $(n - x)/2$ tanesi $x$'te başlar, en çok $(x - 1)/2$ tanesi $x$'te biter ve en çok $\min(x - 1, n - x)$ tanesinin ortasında $x$ vardır. Dolayısıyla bir $P$ dizisi en çok $3(n - 2)$ başka diziyle kesişir. $x < y$ sayılarının ikisi birden en çok üç dizide bulunur; üçüncü sayı $2x - y$, $(x + y)/2$ ya da $2y - x$'tir. Dolayısıyla $P$'nin en çok $6$ başka diziyle iki ortak sayısı vardır ve
$$ \Delta \le N_3 \big( 3(n - 2) p^5 + 6 p^4 \big) = \mu \big( 3(n - 2) p^2 + 6p \big) . $$ {#eq:jsn-ap-delta}

::: proposition prop:jsn-progressions (Rastgele bir kümede dizi bulunmaması) {lean="none: rests on thm:jsn-janson"}
$X$, $R$ içindeki $3$ terimli dizilerin sayısı olsun.

1. $n \ge 81$ ve $0 \le p \le 1/(3 \sqrt{n})$ ise $e^{-p^3 n^2 / 2} \le \mathbb{P}(X = 0) \le e^{-p^3 n^2 / 16}$ olur.
2. $n \ge 36$ ve $1/(3 \sqrt{n}) \le p \le 1$ ise $(1 - p)^n \le \mathbb{P}(X = 0) \le e^{-np/144}$ olur.
:::

::: proof
1. Burada $3(n - 2)p^2 + 6p \le 1/3 + 2/\sqrt{n} \le 5/9$'dur, dolayısıyla @eq:jsn-ap-delta gereğince $\Delta \le 5\mu/9$ olur. Dolayısıyla @thm:jsn-janson, $\mathbb{P}(X = 0) \le e^{-\mu + 5\mu/18} = e^{-13\mu/18}$ verir. $\mu \ge n^2 p^3 / 8$ ve $13/144 \ge 1/16$ ile bu en çok $e^{-p^3 n^2/16}$'dır. Alt sınır için, her $\mathbb{P}(A_P) = p^3 \le 1/27$'dir, dolayısıyla @eq:jsn-harris, $\mathbb{P}(X = 0) \ge e^{-\mu/(1 - p^3)} \ge e^{-2\mu}$ verir ve $2\mu \le n^2 p^3 / 2$'dir.
2. Boş kümede hiç dizi yoktur ve bu, alt sınırı verir. Üst sınır için $np \ge \sqrt{n}/3 \ge 2$'dir, dolayısıyla $3(n - 2)p + 6 \le 6np$ olur. @eq:jsn-ap-delta gereğince $\mu^2/\Delta \ge N_3 p^2 / (6np) \ge np/48$'dir. Ayrıca $9np^2 \ge 1$ olduğundan $\mu \ge n^2 p^3 / 8 \ge np/72$'dir. Dolayısıyla @eq:jsn-combined, $\mathbb{P}(X = 0) \le e^{-np/144}$ verir.
:::

Demek ki $-\ln \mathbb{P}(X = 0)$, $p = n^{-1/2}$'nin altında $n^2 p^3$ mertebesindedir. Bunun üstünde ve $p \le 1/2$ için $np$ mertebesindedir, çünkü orada $(1 - p)^n \ge e^{-2np}$'dir. Eşiğin altında diziler seyrektir ve neredeyse bağımsızdır. Eşiğin üstünde, hiç dizi bulunmamasının ucuz bir yolu $R$'de az sayı olmasıdır ve bunun bedeli bir $e^{-\Theta(np)}$ çarpanıdır.

## n = 100 için sayılar

$n = 100$ için @fig:jsn-progressions programı $N_3 = 2450$ diziyi listeler ve bağımlı çiftleri sayar. Şunu bulur:
$$ \Delta = 537632 \, p^5 + 8034 \, p^4 , $$
bu, @eq:jsn-ap-delta içindeki $N_3 (294 p^5 + 6 p^4)$ sınırının altındadır. İki toplam $p = 0.0604$'te eşittir. $p = 0.04$'te sınırlar $0.8549$ ve $0.8878$, kestirim ise $0.874$'tür.

::: figure fig:jsn-progressions {fig=d4-jsn-progressions width=1}
$[100]$'ün $p$ yoğunluklu rastgele bir alt kümesinin $3$ terimli hiçbir dizi içermemesi olasılığı. Noktalar, her $p = 0.02, 0.04, \dots, 0.24$ için $20\,000$ örnekten elde edilen kestirimlerdir (tohum 5): $p = 0.04$'te $0.874$, $p = 0.12$'de $0.133$ ve $p = 0.24$'te $0.00015$. Üst eğri (mavi) Janson sınırı, $p = 0.0604$'teki $\Delta = \mu$ kesikli çizgisinden sonra ise onun genişletilmiş biçimidir. Aynı üç noktada $0.8878$, $0.5512$ ve $0.2833$'tür. Alt eğri (gri), Harris sınırı ile $(1 - p)^{100}$'ün büyük olanıdır.
:::

$n = 100$'de üst sınır, büyük $p$ için kestirimlerden uzaktır. Madde 2'nin sabitleri zayıftır, ama üssün $np$ mertebesi doğrudur.

::: check chk:jsn-arithmetic
1. $[6]$ içindeki $3$ terimli dizileri sayın ve $n(n - 2)/4$ ile karşılaştırın.
2. $[7]$ içindeki hangi diziler hem $2$'yi hem $4$'ü içerir?
3. 2\. maddenin alt sınırı neden $e^{-n^2 p^3}$ mertebesinde değildir?
:::
