---
title: Seyrek olaylar üstel olarak azalır
source: content/P3-probability-theory/08-large-deviations/01-ldev-rare.md
source_hash: "8cbcf593"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısımda tura sayısının kuyruğu $\mathbb{P}(S_n \ge xn)$ kesin olarak hesaplanır ve kuyruğun, açık bir $I$ fonksiyonuyla $e^{-n I(x)}$ gibi azaldığı görülür. Merkezî limit teoremi üssü yanlış verir.

## Ortalamadan uzaktaki paralar

$S_n$, hilesiz bir madenî paranın $n$ kez atılışındaki tura sayısı olsun. Yani $\mathbb{P}(S_n = k) = \binom{n}{k} 2^{-n}$. $\mathbb{P}(S_n \ge xn)$ kuyruğu sonlu bir toplamdır ama büyük $n$ için terimleri en küçük kayan noktalı sayıların çok altındadır. Go fonksiyonu `BinomialTail`, terimlerin logaritmalarını en büyük terime göre toplar ve bu yüzden tam göreli doğruluğu korur. $x = 0.6$ için şu tabloyu verir. “normal” satırı, merkezî limit teoreminin $1 - \Phi(2(x - \frac12)\sqrt{n})$ yaklaşımıdır. “Chernoff” satırı ise @ex:lln-chernoff-coin içindeki sınırdır.

| $n$ | $10$ | $50$ | $100$ | $200$ | $500$ | $1000$ |
| --- | --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(S_n \ge 0.6n)$ | $0.37695$ | $0.10132$ | $0.028444$ | $0.0028426$ | $4.4700 \times 10^{-6}$ | $1.3642 \times 10^{-10}$ |
| $-\frac1n \log \mathbb{P}(S_n \ge 0.6n)$ | $0.0976$ | $0.0458$ | $0.0356$ | $0.0293$ | $0.0246$ | $0.0227$ |
| normal | $0.26354$ | $0.07865$ | $0.022750$ | $0.0023389$ | $3.8721 \times 10^{-6}$ | $1.2698 \times 10^{-10}$ |
| Chernoff | $0.8176$ | $0.3654$ | $0.13351$ | $0.017826$ | $4.2426 \times 10^{-5}$ | $1.7999 \times 10^{-9}$ |

İkinci satır bir limite doğru yavaşça düşer. Bölümün başındaki @fig:ldev-opening içinde kuyruğun logaritması $n$'ye göre neredeyse bir doğrudur ve doğrunun eğimi $-I(0.6)$'dır. Burada
$$ I(x) = x \log (2x) + (1 - x) \log \big(2(1 - x)\big) , \qquad 0 \le x \le 1 . $$ {#eq:ldev-coin-rate}
$I(0.6) = 0.6 \log 1.2 + 0.4 \log 0.8 = 0.020136$ olur. Bu, @ex:lln-chernoff-coin içindeki $D(0.6 \,\|\, 0.5)$ sayısıdır.

## Açık üslü üstel azalma

Chernoff sınırı, $x \ge \frac12$ için $\mathbb{P}(S_n \ge xn) \le e^{-n I(x)}$ verir (@thm:chernoff-bound). Aynı biçimde bir alt sınır için toplamın yalnızca bir terimi yeter.

::: example ex:ldev-coin-bounds (Hilesiz bir madenî para için iki sınır)
$\frac12 \le x < 1$ olsun. $k = \lceil xn \rceil$, $k \ge xn$ koşulunu sağlayan en küçük tam sayı olsun ve $y = k/n$ olsun. Şunu iddia ediyoruz:
$$ \frac{1}{n + 1} \, e^{-n I(y)} \le \mathbb{P}(S_n \ge xn) \le e^{-n I(x)} . $$ {#eq:ldev-coin-bounds}
Sağ taraf Chernoff sınırıdır. Sol taraf için hilesiz madenî parayı, $y$ olasılıkla tura veren parayla karşılaştırın. Kısa bir hesap şunu verir:
$$ 2^{-n} = y^k (1 - y)^{n - k} \, e^{-n I(y)} , $$
çünkü sağ tarafın $\log$ değeri $k \log y + (n - k) \log (1 - y) - k \log (2y) - (n - k) \log (2(1 - y)) = -n \log 2$ olur. Buradan şu çıkar:
$$ \mathbb{P}(S_n \ge xn) \ge \mathbb{P}(S_n = k) = \binom{n}{k} y^k (1 - y)^{n - k} \, e^{-n I(y)} . $$
$\binom{n}{k} y^k (1 - y)^{n - k}$ çarpanı, $n$ denemeli ve başarı olasılığı $y = k/n$ olan binom dağılımının $k$'deki kütlesidir. Bu kütleler $k$'ye kadar artar, $k$'den sonra azalır. Çünkü $j + 1$ ve $j$'deki kütlelerin oranı $\frac{(n - j) y}{(j + 1)(1 - y)}$'dir ve bu oran ancak ve ancak $j + 1 \le k + y$ ise en az $1$'dir. Demek ki $k$'deki kütle, toplamı $1$ olan $n + 1$ kütlenin en büyüğüdür ve en az $1/(n + 1)$'dir.
:::

$y \to x$ olduğundan ve $I$, $[0, 1]$ üzerinde sürekli olduğundan, @eq:ldev-coin-bounds eşitsizliğinin iki tarafı şunu verir:
$$ \lim_{n \to \infty} \frac1n \log \mathbb{P}(S_n \ge xn) = -I(x) , \qquad \frac12 \le x \le 1 . $$ {#eq:ldev-coin-limit}
$x = 1$ için bu, $\mathbb{P}(S_n = n) = 2^{-n}$ kesin değeridir ve $I(1) = \log 2$ olur. $1/(n + 1)$ gibi $n$'nin kuvveti olan çarpanlar, tablodaki yavaş yaklaşmanın nedenidir: $\frac1n \log (n + 1)$, $n = 1000$'de hâlâ $0.0069$'dur. Stirling formülüyle (@thm:stirling) yapılan daha ince bir sayım, gerçek çarpanın $1/\sqrt{n}$ mertebesinde olduğunu gösterir. P1'deki @fig:lln-chernoff de bunu düşündürür.

## Merkezî limit teoremi ne söyler

Merkezî limit teoremi $S_n$'yi $\sqrt{n}$ ölçeğinde anlatır: her sabit $a$ için $\mathbb{P}(S_n \ge \frac n2 + \frac{a}{2}\sqrt{n}) \to 1 - \Phi(a)$ olur. $x > \frac12$ olan $\{S_n \ge xn\}$ olayı ise $n$ ölçeğindedir. Burada $a = 2(x - \frac12)\sqrt{n} \to \infty$ olur ve teorem yalnızca olasılığın $0$'a yakınsadığını söyler. Normal kuyruk $1 - \Phi(a)$, $e^{-a^2/2}$ gibi davranır, bu da $e^{-2n(x - 1/2)^2}$'dir. Yani normal yaklaşımın üssü $I(x)$ yerine $2(x - \frac12)^2$'dir. @eq:ldev-coin-rate fonksiyonunun $\frac12$ noktasındaki Taylor serisi şudur:
$$ I(x) = 2 \Big(x - \frac12\Big)^2 + \frac43 \Big(x - \frac12\Big)^4 + \cdots , $$
Dolayısıyla iki üs ikinci mertebeye kadar uyuşur. $x = 0.6$'da bunlar $0.020136$ ve $0.02$'dir ve normal yaklaşım $n = 1000$'e kadar iyidir. $x = 0.8$'de bunlar $0.192745$ ve $0.18$'dir ve hata üstel olarak büyür:

| $n$ | $50$ | $100$ | $200$ | $500$ | $1000$ |
| --- | --- | --- | --- | --- | --- |
| $\mathbb{P}(S_n \ge 0.8n)$ | $1.1931 \times 10^{-5}$ | $5.5795 \times 10^{-10}$ | $1.6920 \times 10^{-18}$ | $8.2981 \times 10^{-44}$ | $8.2250 \times 10^{-86}$ |
| normal | $1.1045 \times 10^{-5}$ | $9.8659 \times 10^{-10}$ | $1.0760 \times 10^{-17}$ | $2.4232 \times 10^{-41}$ | $1.4078 \times 10^{-80}$ |
| oran | $0.926$ | $1.77$ | $6.36$ | $292$ | $1.71 \times 10^5$ |

$n = 500$'den itibaren normal yaklaşım, gerçek değerin üst sınırı olan Chernoff sınırından bile büyüktür. Merkezî limit teoremi $\sqrt{n}$ mertebesindeki sapmalar hakkında bir ifadedir ve $n$ mertebesindeki sapmalar için güvenilir hiçbir şey söylemez.

::: pitfall pit:ldev-clt-tails (Uzak kuyrukta normal yaklaşım)
Üsteki küçük bir göreli hata büyük bir çarpana dönüşür: $n = 1000$ için $e^{n(0.192745 - 0.18)} = e^{12.7}$. $\mathbb{P}(S_n \ge \frac n2 + a\sqrt{n})$ için, $a$ orta büyüklükteyse normal yaklaşımı kullanın. $x$ sabitken $\mathbb{P}(S_n \ge xn)$ için oran fonksiyonu $I$'yı kullanın.
:::

Bölümün geri kalanı üç soruyu yanıtlar. Diğer dağılımlar için $I$ nereden gelir? Chernoff sınırı üs bakımından her zaman keskin midir? Dağılım bir para olmadığında, alt sınırdaki tek $\mathbb{P}(S_n = k)$ terimi yerine ne gelir?

::: check chk:ldev-rare
1. @eq:ldev-coin-rate formülünden $I(0.7)$ değerini hesaplayın ve @eq:ldev-coin-bounds ile $\mathbb{P}(S_{100} \ge 70)$ olasılığını alttan ve üstten sınırlayın.
2. Simetri gereği $\lim \frac1n \log \mathbb{P}(S_n \le 0.4 n)$ kaçtır?
3. $x = 0.6$ için Chernoff sınırının $10^{-6}$'nın altına inmesi için $n$ ne kadar büyük olmalıdır?
:::
