---
title: Bin madenî para
source: content/P8-high-dimensional-probability/01-sub-gaussian/01-sgv-opening.md
source_hash: "712e612c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Hilesiz bir madenî parayı 1000 kez atın ve $H$ tura sayısı olsun. Beklenen değeri 500, varyansı 250, standart sapması yaklaşık 15.8'dir. 600 veya daha fazla tura gelmesi ne kadar olasıdır?

| yöntem | kullandığı bilgi | $\mathbb{P}(H \ge 600)$ için değer |
| --- | --- | --- |
| Chebyshev (@thm:chebyshev-inequality) | varyans | en çok $0.025$ |
| Hoeffding (@thm:hoeffding) | değerler $[0, 1]$ içindedir | en çok $e^{-20} \approx 2.1 \cdot 10^{-9}$ |
| kesin toplam | dağılımın tamamı | $1.4 \cdot 10^{-10}$ |

Chebyshev sınırı 10'un sekizinci kuvveti kadar bir çarpanla yanılır, Hoeffding sınırı ise yalnızca yaklaşık 15 kat kaybeder. @fig:sgv-opening, 620'ye kadar bütün eşikler için sınırları gösterir.

## Hangi özellik?

Bir madenî paranın hangi özelliği $e^{-t^2}$ gibi bir kuyruk verir? Cevap, P1'deki Hoeffding eşitsizliğinin ispatındadır. İspat $\mathbb{P}(S \ge t) \le e^{-\lambda t}\,\mathbb{E}[e^{\lambda S}]$ yazar ve son beklenen değeri bağımsız terimler üzerinden bir çarpıma ayırır. Terimlerin sınırlı olması yalnızca bir kez, merkezlenmiş bir $X$ parası için $\mathbb{E}[e^{\lambda X}] \le e^{\lambda^2/8}$ sınırında kullanılır.

Demek ki $\mathbb{E}[e^{\lambda X}] \le e^{a\lambda^2}$ biçiminde bir sınırı olan her değişken de aynı işi görür. Beklenen değeri 0 olan bir Gauss değişkeni bunu eşitlikle sağlar ve sınırlı değildir. Kısım 1.2, beklenen değeri 0 olan bir değişken için bunun kuyruğun bir özelliği olduğunu gösterir: bir $c > 0$ için $\mathbb{P}(|X| \ge t)$ en çok $e^{-ct^2}$ mertebesindedir.

## Bu özellik olmadan geriye ne kalır?

Şimdi $X_1, \ldots, X_n$, beklenen değeri 1 olan üstel dağılıma sahip bağımsız bekleme süreleri olsun. Bunlardan birinin kuyruğu $\mathbb{P}(X_1 \ge s) = e^{-s}$ olur. Toplamları $S$'nin beklenen değeri $n$, varyansı $n$'dir. Büyük bir terim büyük bir toplam verir: $\mathbb{P}(S \ge n + t) \ge \mathbb{P}(X_1 \ge n + t) = e^{-n-t}$. Bu yüzden $2e^{-ct^2/n}$ biçimindeki hiçbir sınır bütün $t$ değerleri için geçerli olamaz.

Ama merkezî limit teoremi, $S$'nin beklenen değerinin yakınında bir Gauss değişkenine benzediğini söyler. Demek ki iki rejim olmalıdır. $n = 1000$ için $S$'nin kesin kuyruğu sonlu bir toplamdır ve @sec:sgv-computing kısmındaki program onu hesaplar.

| $t$ | $50$ | $100$ | $200$ | $400$ | $1000$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(S \ge 1000 + t)$ | $5.9 \cdot 10^{-2}$ | $1.1 \cdot 10^{-3}$ | $1.3 \cdot 10^{-9}$ | $8.0 \cdot 10^{-30}$ | $6.8 \cdot 10^{-136}$ |
| varyansı $1000$ olan Gauss kuyruğu | $5.7 \cdot 10^{-2}$ | $7.8 \cdot 10^{-4}$ | $1.3 \cdot 10^{-10}$ | $5.7 \cdot 10^{-37}$ | $9.0 \cdot 10^{-220}$ |

$t = 50$ için iki satır birbirine yakındır, $t = 1000$ için ise aralarında 10'un 84'üncü kuvveti kadar bir çarpan vardır. @sec:sgv-bernstein kısmındaki Bernstein eşitsizliği her iki rejimi tek formülle betimler.

::: check chk:sgv-opening
1. Hoeffding eşitsizliği en az 550 tura için ne verir? Kesin değer $8.7 \cdot 10^{-4}$'tür.
2. $X$'in yoğunluğu $|x| \ge 1$ için $\frac{3}{2}|x|^{-4}$ olsun. Hangi $\lambda$ değerleri için $\mathbb{E}[e^{\lambda X}]$ sonludur? $X$, $\mathbb{E}[e^{\lambda X}] \le e^{a\lambda^2}$ biçiminde bir sınırı sağlayabilir mi?
:::
