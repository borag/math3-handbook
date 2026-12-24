---
title: Sonsuz sayıda değişken
source: content/P8-high-dimensional-probability/10-chaining/01-chn-opening.md
source_hash: "4082424f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$(B_t)$ bir [[brownian-motion|Brown hareketi]] olsun. Bir yolun $[0, 1]$ üzerindeki maksimumu $\lvert B_1 \rvert$ ile aynı dağılıma sahiptir (@prop:brown-maximum), dolayısıyla
$$ \mathbb{E} \max_{0 \le t \le 1} B_t = \mathbb{E} \lvert B_1 \rvert = \sqrt{2/\pi} = 0.798 . $$ {#eq:chn-brownian-max}
Bu formülü bilmediğimizi varsayalım ve $N$ tane değişkene, $B_{1/N}, B_{2/N}, \ldots, B_1$ değişkenlerine bakalım. Bunların her biri, varyansı en çok $1$ olan bir Gauss değişkenidir. Dolayısıyla @prop:sgv-maximum bize $\sqrt{2 \log N}$ sınırını verir; bu sınır $N = 1000$ için $3.72$, $N = 10^6$ için $5.26$ olur. $N$ ile birlikte $\infty$'a ıraksar. Gerçek beklenen değerler ise $0.779$ ve $0.797$'dir.

Bu sınır bağımsız değişkenler için neredeyse doğrudur, ama burada $B_{i/N}$ ile $B_{(i+1)/N}$ arasındaki fark yalnızca yaklaşık $1/\sqrt N$ kadardır.

## Dyadik noktalardan bir zincir

$D_k$, $2^{-k}$'nin $[0, 1]$ içindeki katlarının kümesi olsun. $i$ tek sayı olmak üzere her $s = i 2^{-k}$ noktasına, $D_{k-1}$ içindeki $\pi_k(s) = s - 2^{-k}$ ebeveyni verilir; $D_{k-1}$'in bir noktası ise kendi kendisinin ebeveynidir. $t \in D_m$ için ebeveynleri $D_0 = \{0, 1\}$ kümesinin bir noktasına kadar izleyin: $t_m = t$ ve $t_{k-1} = \pi_k(t_k)$ alın. O zaman şu elde edilir:
$$ B_t = B_{t_0} + \sum_{k=1}^m ( B_{t_k} - B_{t_{k-1}} ) \le \max(B_0, B_1) + \sum_{k=1}^m \max_{s \in D_k} ( B_s - B_{\pi_k(s)} ) . $$ {#eq:chn-dyadic}
Sağ taraf $t$'ye bağlı değildir. $k$ adımında, varyansı $2^{-k}$ olan $2^{k-1}$ değişken ve $0$ değişkeni vardır. @prop:sgv-maximum gereğince bu adımdaki maksimumun beklenen değeri en çok $\sqrt{2 \cdot 2^{-k} \log(2^{k-1} + 1)}$ olur. $\mathbb{E} \max(0, B_1) = 1/\sqrt{2\pi}$ olduğundan, her $m$ için şu geçerlidir:
$$ \mathbb{E} \max_{t \in D_m} B_t \le \frac{1}{\sqrt{2\pi}} + \sum_{k=1}^\infty \sqrt{2^{1-k} \log(2^{k-1} + 1)} = 4.90 . $$ {#eq:chn-dyadic-bound}
$m \to \infty$ için monoton yakınsaklık ve yolların sürekliliği, $[0, 1]$ üzerindeki maksimum için aynı sınırı verir. Bu sayı olması gerekenin altı katıdır, ama sonludur. Yalnızca iki olgu kullandık: artışların büyüklüğü ve bir ağın her ölçekte ihtiyaç duyduğu nokta sayısı.

Genel bir indis kümesi için dyadik noktaların yerini ağlar, $2^k$ sayılarının yerini de örtme sayıları alır. Artışlarının bir uzaklıkla kontrol edilmesi için bir sürecin neye ihtiyacı vardır?

::: check chk:chn-opening
1. $t = \frac58 \in D_3$ için $t_2$, $t_1$ ve $t_0$ hangi noktalardır?
2. Birleşim sınırı $D_m$ ızgarası için $\sqrt{2 \log 2^m}$ verir. Bu değer hangi $m$ için $4.90$'ın üstündedir?
3. $k$ adımındaki değişkenlerin varyansı $2^{-k}$ yerine $1/k^2$ olsun. Aynı ispat sonlu bir sınır verir mi?
:::
