---
title: "Bağlantı: doğru ve düzlem üzerinde olasılıklar"
source: content/N6-measure/02-sigma-algebras/07-salg-link-p1.md
source_hash: "e6dc51b4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, P1'in ifade edip bu cilde bıraktığı üç sonucu ispatlar. Sonraki bölümler bu kısma dayanmaz.

## Doğru ve düzlem üzerinde olasılıklar {#sec:salg-probability link=P1}

P1'deki bir [[probability-space|olasılık uzayı]] $(\Omega, \mathcal{F}, \mathbb{P})$ (@def:probability-space), $\mathbb{P}(\Omega) = 1$ olan bir ölçü uzayıdır ve olaylardan oluşan [[sigma-algebra|σ-cebiri]] (@def:sigma-algebra), @def:salg-sigma-algebra anlamında bir σ-cebirdir. Bu yüzden bu bölümdeki her şey olasılıklar için de geçerlidir. Özellikle teklik teoremi, P1'in açık bıraktığı üç ispatı verir.

Birincisi @thm:uniform-interval-exists teoreminin teklik yarısıdır: $0 \le c \le d \le 1$ için $\mathbb{P}([c, d]) = d - c$ olacak biçimde $\mathcal{B}([0, 1])$ üzerinde en fazla bir $\mathbb{P}$ olasılığı vardır. $[0, 1]$ içindeki kapalı aralıklar, $\emptyset$ ile birlikte, $[0, 1]$'i içeren bir π-sistemi oluşturur. Bu aralıklar $\mathcal{B}([0, 1])$'i üretir: $[0, 1]$'in bir açık kümesi, $[0, 1]$ içinde açık olan aralıkların sayılabilir bir birleşimidir ve bu aralıkların her biri kapalı aralıkların sayılabilir bir birleşimidir. Bu türden iki olasılık bu π-sisteminde aynı değerleri aldığı için @thm:salg-uniqueness gereğince eşittir. Böyle bir olasılığın var olduğunu Bölüm 3 ispatlar.

İkincisi @thm:rv-uniqueness teoremidir: her $x$ için $\mu((-\infty, x]) = \nu((-\infty, x])$ olan, $\mathcal{B}(\mathbb{R})$ üzerindeki iki $\mu$ ve $\nu$ olasılığı eşittir. Bu, @cor:salg-line sonucunun ikinci iddiasıdır. P1'in diliyle, bir [[distribution-function|dağılım fonksiyonu]] [[distribution|dağılımı]] belirler (@def:distribution); @fig:salg-uniqueness içindeki resmin sağ paneli de bunu düşündürür.

Üçüncüsü, [[joint-distribution-function|ortak dağılım fonksiyonu]] $F_{X,Y}$ olan bir [[random-vector|rastgele vektör]] $(X, Y)$ için @thm:jd-joint-cdf-determines teoremidir (@def:joint-cdf). $Q(x, y) = (-\infty, x] \times (-\infty, y]$ bölgeleri bir π-sistemi oluşturur, çünkü $Q(x, y) \cap Q(x', y') = Q(\min(x, x'), \min(y, y'))$. Bu bölgeler $\mathcal{B}(\mathbb{R}^2)$'yi üretir. Her bölge kapalıdır, dolayısıyla bir Borel kümesidir. Tersine, $a < b$ ve $c < d$ için
$$ (a, b] \times (c, d] = \big(Q(b, d) \setminus Q(a, d)\big) \setminus \big(Q(b, c) \setminus Q(a, c)\big) , $$
olduğundan kutular bu bölgelerin ürettiği σ-cebirin içindedir; @prop:salg-dyadic gereğince $\mathcal{B}(\mathbb{R}^2)$ de içindedir. $B \mapsto \mathbb{P}((X, Y) \in B)$ ortak dağılımı, $\mathcal{B}(\mathbb{R}^2)$ üzerinde bir olasılıktır. Bu olasılığın $Q(x, y)$ üzerindeki değeri $F_{X,Y}(x, y)$'dir. Böylece aynı ortak dağılım fonksiyonuna sahip iki rastgele vektör, @thm:salg-uniqueness gereğince aynı ortak dağılıma sahiptir.

Son iddia bağımsız değişken gruplarıyla ilgilidir. P1 bir sonraki iddiayı yalnızca kesikli değişkenler için ispatladı ve @prop:jd-functions-independent önermesinden sonra, iddianın teklik teoremiyle genel durumda da geçerli olduğunu söyledi. İşte ispat.

$X_1, \dots, X_n$ [[independent-random-variables|bağımsız rastgele değişkenler]] (@def:independent-random-variables) olsun, $1 \le k < n$ alalım ve $V = (X_1, \dots, X_k)$ ile $W = (X_{k+1}, \dots, X_n)$ diyelim. Önce, her Borel kümesi $B \subseteq \mathbb{R}^k$ için $\{V \in B\}$ bir olaydır. Gerçekten de $\{V \in B\} \in \mathcal{F}$ olacak biçimdeki $B$ kümeleri bir σ-cebir oluşturur, çünkü $\{V \in B^c\} = \{V \in B\}^c$ ve $\{V \in \bigcup_j B_j\} = \bigcup_j \{V \in B_j\}$. Bu σ-cebir her kutuyu içerir, çünkü $\{V \in (a_1, b_1] \times \dots \times (a_k, b_k]\} = \bigcap_i \{a_i < X_i \le b_i\}$. Dolayısıyla @prop:salg-dyadic gereğince $\mathcal{B}(\mathbb{R}^k)$'yi de içerir.

Şimdi, tüm Borel kümeleri $B \subseteq \mathbb{R}^k$ ve $C \subseteq \mathbb{R}^{n-k}$ için şu eşitliği gösterelim:
$$ \mathbb{P}(V \in B, \ W \in C) = \mathbb{P}(V \in B) \, \mathbb{P}(W \in C) $$
$\mathbb{R}$'nin Borel kümelerinin $B = B_1 \times \dots \times B_k$ ve $C = B_{k+1} \times \dots \times B_n$ çarpımları için bu, bağımsızlığın çarpım formülüdür. Formülü üç kez kullanırız: önce bütün $n$ küme için, sonra $W$'nin indisleri için $B_i = \mathbb{R}$ alarak, sonra da $V$'nin indisleri için. Borel kümelerinin çarpımları $\mathbb{R}^k$ içinde bir π-sistemi oluşturur, çünkü $(B_1 \times \dots \times B_k) \cap (B_1' \times \dots \times B_k') = (B_1 \cap B_1') \times \dots \times (B_k \cap B_k')$. Bu sistem $\mathbb{R}^k$'yi ve kutuları içerir, dolayısıyla $\mathcal{B}(\mathbb{R}^k)$'yi üretir.

Adım 1. Bir $C$ çarpımını sabitleyin. $B \mapsto \mathbb{P}(V \in B, W \in C)$ ve $B \mapsto \mathbb{P}(V \in B) \, \mathbb{P}(W \in C)$ fonksiyonları $\mathcal{B}(\mathbb{R}^k)$ üzerinde birer sonlu ölçüdür. Çarpımlar üzerinde ve $\mathbb{R}^k$ üzerinde aynı değerleri alırlar. @thm:salg-uniqueness gereğince bütün Borel kümeleri $B$ üzerinde de aynı değerleri alırlar.

Adım 2. Bir Borel kümesi $B \subseteq \mathbb{R}^k$ sabitleyin. Adım 1'den dolayı $C \mapsto \mathbb{P}(V \in B, W \in C)$ ve $C \mapsto \mathbb{P}(V \in B) \, \mathbb{P}(W \in C)$ ölçüleri, $\mathbb{R}^{n-k}$'nin Borel kümelerinin çarpımları üzerinde aynı değerleri alır; bu yüzden bütün Borel kümeleri $C$ üzerinde de aynı değerleri alırlar.

Son olarak, her Borel kümesi $D \subseteq \mathbb{R}$ için $G^{-1}(D)$ ve $H^{-1}(D)$ birer Borel kümesi olan $G : \mathbb{R}^k \to \mathbb{R}$ ve $H : \mathbb{R}^{n-k} \to \mathbb{R}$ fonksiyonlarını alalım; sürekli fonksiyonlar buna örnektir. O zaman $\{G(V) \in D\} = \{V \in G^{-1}(D)\}$ olur, $H$ için de aynısı geçerlidir, dolayısıyla $G(V)$ ve $H(W)$ bağımsızdır. Bu, @prop:jd-functions-independent önermesinin gruplama iddiasıdır; yalnızca “kesikli” sözcüğü yoktur. Bölüm 4 bu tür $G$ ve $H$ fonksiyonlarına Borel ölçülebilir fonksiyonlar der. P3 aynı iki adımı bağımsız σ-cebirler için kullanır.
