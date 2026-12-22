---
title: "Büyük çevre ve büyük kromatik sayı, yeniden"
source: content/D4-probabilistic-method/02-alterations/03-altr-girth.md
source_hash: "58aecb86"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

D3, Erdős teoremini (@thm:vcol-erdos-girth) ispatladı: her $k$ ve $g$ için, [[girth|çevresi]] $g$'den ve kromatik sayısı $k$'den büyük bir çizge vardır. İspatı silme yöntemidir. $p = n^{\theta - 1}$ ve $0 < \theta < 1/g$ olan bir $G(n, p)$ rastgele çizgesinde, pozitif olasılıkla, uzunluğu en çok $g$ olan döngülerin sayısı $n/2$'den azdır ve büyüklüğü $a = \lceil 3 \ln n / p \rceil$ olan bir bağımsız küme yoktur. Her kısa döngüden bir köşe çıkarılır. Kalan çizgenin $n/2$'den çok köşesi vardır, çevresi $g$'den büyüktür ve $\alpha < a$'dır, dolayısıyla kromatik sayısı $n / (2a)$'dan büyüktür.

İlk adım, kısa döngülerin beklenen sayısını ister. D3 bunu her $i$ uzunluğu için $n^i p^i$ ile sınırladı. Kesin değer şudur.

::: proposition prop:altr-short-cycles (Rastgele bir çizgede kısa döngüler) {lean="none: counts of cycles in `G(n, p)`, which needs a theory of copies in random graphs"}
$3 \le \ell \le n$ olsun. $G(n, p)$'de uzunluğu $\ell$ olan döngülerin beklenen sayısı şudur:
$$ \frac{n^{\underline{\ell}} \, p^\ell}{2 \ell} , \qquad n^{\underline{\ell}} = n (n - 1) \cdots (n - \ell + 1) . $$ {#eq:altr-cycles-mean}
Demek ki uzunluğu en çok $g$ olan döngülerin sayısı $X_g$'nin beklenen değeri şunu sağlar:
$$ \mathbb{E}[X_g] = \sum_{\ell = 3}^{g} \frac{n^{\underline{\ell}} \, p^\ell}{2 \ell} \le \sum_{\ell = 3}^{g} \frac{(np)^\ell}{2 \ell} . $$
:::

::: proof
Birbirinden farklı köşelerden oluşan bir $(v_1, \dots, v_\ell)$ dizisi, $K_n$ içinde ayrıtları $v_1 v_2, \dots, v_{\ell - 1} v_\ell, v_\ell v_1$ olan döngüyü verir. Böyle $n^{\underline{\ell}}$ dizi vardır. Her döngü $2 \ell$ diziden gelir: döngünün, bir dizinin başlayabileceği $\ell$ köşesi ve iki yönü vardır. Demek ki $K_n$'nin uzunluğu $\ell$ olan $n^{\underline{\ell}} / (2 \ell)$ döngüsü vardır. Sabit bir döngünün $\ell$ ayrıtı vardır, bu yüzden @lem:vcol-random-pairs gereğince $p^\ell$ olasılıkla $G(n, p)$'dedir. Beklenen değerin doğrusallığı @eq:altr-cycles-mean eşitliğini verir; $\ell$ üzerinden toplam da $n^{\underline{\ell}} \le n^\ell$ ile ikinci iddiayı verir.
:::

$p = n^{\theta - 1}$ ile $np = n^\theta$ elde ederiz ve sınır en çok $g \, n^{\theta g}$'dir. $\theta g < 1$ olduğundan bu, büyük $n$ için $n$'nin küçük bir parçasıdır. @fig:altr-girth, beklenen değerin $n$'nin ne kadar hızlı gerisinde kaldığını gösteriyor.

::: figure fig:altr-girth {fig=d4-altr-girth width=1}
$p = n^{\theta - 1}$ ile $G(n, p)$'de uzunluğu 3 ve 4 olan döngülerin beklenen sayısının $n/2$'ye oranı, $\theta = 1/8$, $1/6$ ve $1/5$ için. Markov eşitsizliği gereğince bu oran, en az $n/2$ kısa döngü bulunması olasılığını sınırlar. $n^{4\theta - 1}$ gibi 0'a yakınsar.
:::

D3'teki silme köşeleri çıkarır, çünkü $\alpha$ üzerindeki sınırı köşeler taşır. Yalnızca ayrıtların sayısı önemliyse ayrıtları çıkarmak daha iyidir.

::: example ex:altr-girth-edges (Çok ayrıtlı, kısa döngüsü olmayan çizge)
$g \ge 3$ olsun. $n$ köşeli, çevresi $g$'den büyük ve çok ayrıtlı bir çizge bulacağız. $np = t \ge 2$ olan $G(n, p)$'yi alın. Ayrıtların beklenen sayısı $p \binom{n}{2} = t (n - 1)/2$'dir. @prop:altr-short-cycles ve oranı $1/t \le 1/2$ olan geometrik toplam gereğince
$$ \mathbb{E}[X_g] \le \frac{1}{6} \sum_{\ell = 3}^{g} t^\ell \le \frac{1}{6} \cdot \frac{t^g}{1 - 1/t} \le \frac{t^g}{3} . $$
Her kısa döngüden bir ayrıt çıkarın. Kalan ayrıtların beklenen sayısı en az $t (n - 1)/2 - t^g / 3$'tür. $t = n^{1/(g - 1)}$ alın; o zaman $t^g = t^{g - 1} t = n t$ olur. Beklenen değer bu durumda en az $t (n - 1)/2 - tn/3 = t (n - 3)/6$'dır. Demek ki $n \ge 2^{g - 1}$ için, $n$ köşeli, çevresi $g$'den büyük ve en az
$$ \frac{(n - 3) \, n^{1/(g - 1)}}{6} $$
ayrıtlı bir çizge vardır. $g = 4$ için çizgede $C_3$ ve $C_4$ yoktur ve yaklaşık $n^{4/3}/6$ ayrıt vardır. Sonlu bir projektif düzlemin geliş çizgesinin çevresi 6'dır ve yaklaşık $n^{3/2} / (2 \sqrt{2})$ ayrıtı vardır. Demek ki silme, $n$'nin 1'den büyük üslü bir kuvvetini verir, ama en iyi kuvveti vermez.
:::

Aynı ispat küme sistemleri için de geçerlidir. $k$-düzgün bir hiperçizge, bir köşe kümesinin $k$-kümelerinden oluşan bir ailedir; bu $k$-kümeler onun ayrıtlarıdır. Kromatik sayısı, köşelerin hiçbir ayrıtı tek renkli olmayan bir boyamasındaki en az renk sayısıdır. Uzunluğu $\ell \ge 2$ olan bir döngü, $v_i, v_{i+1} \in e_i$ olan, birbirinden farklı $v_1, \dots, v_\ell$ köşelerinden ve birbirinden farklı $e_1, \dots, e_\ell$ ayrıtlarından oluşan bir dizidir; burada $v_{\ell + 1} = v_1$'dir. Uzunluğu 2 olan bir döngü, iki ortak köşesi olan bir ayrıt ikilisidir.

::: proposition prop:altr-hypergraph-girth (Erdős ve Hajnal) {lean="none: cycles in hypergraphs and a random construction; the proof is long"}
Bütün $k \ge 2$, $g \ge 2$ ve $r \ge 2$ tam sayıları için, uzunluğu en çok $g$ olan döngüsü olmayan ve kromatik sayısı $r$'den büyük olan bir $k$-düzgün hiperçizge vardır.
:::

P. Erdős ve A. Hajnal bunu 1966'da ispatladı [@erdoshajnal1966]. Küçük bir $\theta > 0$ için yaklaşık $n^{1 + \theta}$ ayrıtlı rastgele bir $k$-düzgün hiperçizgenin az sayıda kısa döngüsü vardır ve büyük bağımsız kümesi yoktur. Her kısa döngüden bir köşe çıkarmak, çizgelerde olduğu gibi ispatı bitirir. $k = 2$ için bu @thm:vcol-erdos-girth teoremidir.

::: check chk:altr-girth
1. $K_5$'in uzunluğu 4 olan kaç döngüsü vardır? Cevabınızı @eq:altr-cycles-mean ile kontrol edin.
2. @ex:altr-girth-edges neden ayrıtları çıkarırken @thm:vcol-erdos-girth teoreminin ispatı köşeleri çıkarıyor?
3. @prop:altr-short-cycles önermesinde hangi adım, bir döngünün $\ell$ ayrıtının birbirinden farklı ikililer olmasını kullanır?
:::
