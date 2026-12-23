---
title: "Tam bir halka üzerindeki modüller"
source: content/T5-local-fields/04-complete-dvrs/02-lcdv-modules.md
source_hash: "8cbc1bbf"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{O}_K$ halkası bir [[discrete-valuation-ring|ayrık değerleme halkasıdır]]: idealleri $0$ ve $\pi^n\mathcal{O}_K$ kuvvetleridir (@thm:dede-dvr). Özel olarak bir esas ideal bölgesidir. Bu türden tam bir halka üzerinde modüller hakkındaki bir soru çoğu zaman $\pi$ modülünde cevaplanabilir.

::: lemma lem:lcdv-generators (Üreteçleri yükseltmek) {lean="none: Mathlib has Nakayama's lemma only for finitely generated modules"}
$M$, $\bigcap_n \pi^nM = 0$ olan bir $\mathcal{O}_K$-modül olsun. $m_1, \dots, m_r \in M$, sınıfları $M/\pi M$'yi $k$ üzerinde üreten elemanlar olsun. O zaman $m_1, \dots, m_r$, $M$'yi üretir. Sınıflar $M/\pi M$'nin bir tabanıysa ve $\pi m = 0$ yalnızca $m = 0$ için geçerliyse $m_1, \dots, m_r$, $M$'nin bir tabanıdır.
:::

::: proof
$x \in M$ olsun. Katsayıları basamak basamak kuruyoruz. $x_0 = x$ koyun. $x_j \in M$ bulunmuşsa şunu sağlayan $c_{ij} \in \mathcal{O}_K$ ve $x_{j + 1} \in M$ vardır:
$$ x_j = c_{1j}m_1 + \dots + c_{rj}m_r + \pi x_{j + 1} . $$
$K$ tam olduğundan $a_i = \sum_{j \geq 0} c_{ij}\pi^j$ toplamı $\mathcal{O}_K$'de yakınsar. Her $n$ için $j = n - 1$'e kadar olan kısmi toplamlar şunu verir:
$$ x - \sum_i a_im_i = \pi^nx_n - \sum_i \Bigl( \sum_{j \geq n} c_{ij}\pi^j \Bigr) m_i \in \pi^nM . $$ {#eq:lcdv-lifting}
Demek ki sol taraf $\bigcap_n \pi^nM = 0$'dadır.

Şimdi sınıflar bir taban olsun ve hepsi birden $0$ olmayan katsayılarla $\sum a_im_i = 0$ olsun. $\pi^s$, $\pi$'nin bütün $a_i$'leri bölen en yüksek kuvveti olsun ve $a_i = \pi^sb_i$ yazın. O zaman $\pi^s\sum b_im_i = 0$'dır, dolayısıyla $\pi$ üzerine varsayım gereğince $\sum b_im_i = 0$ olur. Bir $b_i$ bir birimdir. Demek ki sınıflar arasında, $0$ olmayan bir katsayısı olan bir bağıntı vardır ve bu bir çelişkidir.
:::

$\bigcap_n \pi^nM = 0$ olan bir modüle *ayrılmış* modül denir. $M$'nin sonlu üreteçli olduğunu varsaymadık. Bu bir sonuçtur ve burada lemma Nakayama lemmasından güçlüdür.

::: pitfall pit:lcdv-generators (Her iki varsayım da gereklidir)
$M = K$ olsun. O zaman $\pi M = M$'dir, dolayısıyla $M/\pi M = 0$ boş küme tarafından üretilir, ama $M \neq 0$'dır. Bu $M$ ayrılmış değildir. Şimdi $\mathcal{O} = \mathbb{Z}_{(p)}$, paydası $p$ ile aralarında asal olan kesirlerin halkası ve $M = \mathbb{Z}_p$ olsun. Bu $M$ ayrılmıştır ve $M/pM = \mathbb{F}_p$, $1$'in sınıfı tarafından üretilir. Ama $1$, $\mathbb{Z}_p$'yi $\mathbb{Z}_{(p)}$ üzerinde üretmez. Bu $\mathcal{O}$ tam değildir.
:::

## Karakteristiği 0 olan yerel cisimler

İlk uygulamamız $\mathcal{O}_K$ halkasının kendisi üzerinedir.

::: proposition prop:lcdv-over-qp ($\mathbb{Q}_p$'yi içeren yerel cisimler) {lean="none: the proof needs the closure of the rationals in a local field and its module structure over the p-adic integers, which this library has not stated yet"}
$K$, karakteristiği $0$ olan bir yerel cisim olsun ve $k$'nin $q = p^f$ elemanı olsun. O zaman $\mathbb{Q}$'nun $K$'deki kapanışı $\mathbb{Q}_p$'dir ve $\mathcal{O}_K$, rankı $e_Kf$ olan bir serbest $\mathbb{Z}_p$-modüldür. Özel olarak $K$, $\mathbb{Q}_p$'nin derecesi $d = e_Kf$ olan sonlu bir genişlemesidir.
:::

::: proof
$p$ tam sayısı $k$'de $0$'dır, dolayısıyla $0 < \lvert p \rvert < 1$ olur. $K$'nin mutlak değeri $\mathbb{Q}$ üzerinde, aşikâr olmayan, Arşimetçi olmayan ve $\lvert p \rvert < 1$ olan bir mutlak değer verir. Ostrowski teoremi (@thm:padl-ostrowski) gereğince bu, $p$-adik mutlak değere denktir. $\mathbb{Q}$'nun tam $K$ cismindeki kapanışı $\mathbb{Q}$'nun bir tamlamasıdır, dolayısıyla $\mathbb{Q}_p$'dir. $\mathbb{Z}$'nin kapanışı $\mathbb{Z}_p$'dir ve $\mathcal{O}_K$ bir $\mathbb{Z}_p$-modüldür.

Lemmayı, yerel üreteci $p$ olan tam $\mathbb{Z}_p$ halkasına ve $M = \mathcal{O}_K$'ye uyguluyoruz. $p\mathcal{O}_K = \pi^{e_K}\mathcal{O}_K$'dir. Demek ki $M$ ayrılmıştır ve $p$ ile çarpma birebirdir. Her $\pi^i\mathcal{O}_K/\pi^{i + 1}\mathcal{O}_K$ bölüm modülünün $q$ elemanı vardır, dolayısıyla $\mathcal{O}_K/p\mathcal{O}_K$'nin $q^{e_K} = p^{e_Kf}$ elemanı vardır. Bu, boyutu $e_Kf$ olan bir $\mathbb{F}_p$-vektör uzayıdır. Bir tabanın yükseltmeleri $\mathcal{O}_K$'nin $\mathbb{Z}_p$ üzerinde bir tabanıdır.

$K$'nin her elemanı, $\mathcal{O}_K$'nin bir elemanının $p$'nin bir kuvvetine bölünmüş hâlidir. Demek ki bu taban, $K$'nin $\mathbb{Q}_p$ üzerinde bir tabanıdır.
:::

## Daha büyük halkalar

$B$, $\mathcal{O}_K$'yi içeren ve $\pi$'yi bölen bir $\Pi$ elemanı olan bir halka olsun. Basamaklarla $\Pi$'nin kuvvetlerinin çarpımları $B$'yi ne zaman betimler?

::: proposition prop:lcdv-larger-ring (Basamaklardan ve kuvvetlerden bir taban) {lean="none: the proof needs the lemma on lifting generators, which this library has not stated yet"}
$B$, $\mathcal{O}_K$'yi içeren bir değişmeli halka olsun; $\pi$, $B$'de bir sıfır bölen olmasın ve $\bigcap_n \pi^nB = 0$ olsun. $\Pi \in B$, bir $e \geq 1$ tam sayısı için $\Pi^eB = \pi B$ koşulunu sağlasın. $w_1, \dots, w_f \in B$'nin $B/\Pi B$'nin $k$ üzerinde bir tabanını verdiğini varsayalım. O zaman şu $ef$ eleman
$$ w_i\Pi^j , \qquad 1 \leq i \leq f , \quad 0 \leq j < e , $$ {#eq:lcdv-basis}
$B$'nin $\mathcal{O}_K$ üzerinde bir tabanıdır.
:::

::: proof
Önce, bir $b \in B$ için $\pi = \Pi^eb$ olduğundan $\Pi$ bir sıfır bölen değildir. Demek ki $\Pi^j$ ile çarpma bir $B/\Pi B \to \Pi^jB/\Pi^{j + 1}B$ izomorfizması verir ve $w_1\Pi^j, \dots, w_f\Pi^j$'nin sınıfları bu bölüm modülünün $k$ üzerinde bir tabanıdır. Şu zincirin
$$ B \supseteq \Pi B \supseteq \Pi^2B \supseteq \dots \supseteq \Pi^eB = \pi B $$
bölüm modülleri $j = 0, \dots, e - 1$ için bunlardır. Demek ki bütün $w_i\Pi^j$'lerin sınıfları $B/\pi B$'nin $k$ üzerinde bir tabanıdır. Şimdi @lem:lcdv-generators lemmasını $M = B$'ye uygulayın.
:::

::: example ex:lcdv-gaussian ($\mathbb{Z}_2[i]$ halkası)
$i^2 = -1$ ile $B = \mathbb{Z}_2[i]$ olsun. $x^2 + 1$ polinomunun $\mathbb{Z}_2$'de kökü yoktur, çünkü $-1$, $4$ modülünde bir kare değildir. Demek ki $B$ bir tamlık bölgesidir ve $\mathbb{Z}_2$ üzerinde serbesttir, tabanı $1, i$'dir. $\Pi = 1 + i$ koyun. O zaman $\Pi^2 = 2i$'dir, dolayısıyla $\Pi^2B = 2B$ ve $e = 2$ olur. $B/\Pi B = \mathbb{Z}_2[x]/(x^2 + 1, x + 1) = \mathbb{F}_2$'dir, dolayısıyla $f = 1$ olur. Önerme yine bir taban verir: $1, 1 + i$. @thm:lcmp-expansion teoreminin akıl yürütmesi gereğince $B$'nin her elemanı, $s_j \in \{0, 1\}$ ile bir $\sum_{j \geq 0} s_j\Pi^j$ toplamıdır. Örneğin $2 = -i\Pi^2$ ve $-i = 1 - \Pi$'dir.
:::

Bölüm 5 önermeyi, $K$'nin sonlu bir $L$ genişlemesi için $B = \mathcal{O}_L$'ye uygular. O zaman, $e$ dallanma indeksi ve $f$ kalan sınıfı cisimlerinin derecesi olmak üzere, $ef = [L : K]$ çıkar. Bölüm 5 ayrıca $\mathbb{Q}_p$'nin her sonlu genişlemesinin bir yerel cisim olduğunu gösterir. Örneklerimizden ve alıştırmalarımızdan bazıları bunu kuadratik genişlemeler için kullanır, ama hiçbir teoremin ispatı kullanmaz. Şimdilik @prop:lcdv-over-qp önermesindeki özel durum elimizdedir. Karakteristiği $0$ olan her yerel cismin, $e_Kf = [K : \mathbb{Q}_p]$ olan iyi tanımlı bir $(e_K, f)$ çifti vardır.

::: check chk:lcdv-modules
1. $M$, $M/pM \cong \mathbb{F}_p$ olan sonlu üreteçli bir $\mathbb{Z}_p$-modül olsun. Hangi modüller olanaklıdır?
2. @lem:lcdv-generators lemmasının ispatı $K$'nin tam olduğunu nerede kullanır?
3. $K = \mathbb{Q}_2(i)$ olsun. $e_K$, $f$ ve $q$ nedir?
:::
