---
title: "Hesaplamalar"
source: content/G5-algebraic-topology/09-cohomology/06-coh-computations.md
source_hash: "e3c0d887"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım projektif uzayların, Klein şişesinin, mercek uzaylarının ve homolojisi serbest olan uzayların kohomolojisini hesaplar.

## Gerçek projektif uzaylar

::: proposition prop:coh-rpn (Gerçek projektif uzayların kohomolojisi) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$n \ge 1$ olsun. Tam sayı katsayılarıyla
$$ H^k(\mathbb{R}P^n) \cong \begin{cases} \mathbb{Z} & k = 0, \text{ ya da } k = n \text{ tek} , \\ \mathbb{Z}/2 & k \text{ çift}, \ 0 < k \le n , \\ 0 & \text{öteki durumlarda} . \end{cases} $$ {#eq:coh-rpn}
Katsayılar $\mathbb{Z}/2$'de iken $0 \le k \le n$ için $H^k(\mathbb{R}P^n; \mathbb{Z}/2) \cong \mathbb{Z}/2$'dir ve $k > n$ için gruplar $0$'dır.
:::

::: proof
@prop:cw-projective önermesindeki, $0 \le k \le n$ boyutlarının her birinde bir hücresi olan CW yapısını alın. @prop:cell-rpn gereğince $d_k$ hücresel sınırı $k$ çift iken $\pm 2$, $k$ tek iken $0$'dır. İşaretler grupları değiştirmez, dolayısıyla onları $+$ alıyoruz. $\delta^k$ kosınırı $d_{k+1}$'in devriğidir, dolayısıyla $k < n$ olan tek $k$ sayıları için $2$, çift $k$ sayıları için ve $k = n$ için $0$'dır. Hücresel kozincir kompleksi şudur:
$$ \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{2} \cdots \to \mathbb{Z} , $$
burada son grup $n$ derecesindedir. $0$ derecesinde çekirdek $\mathbb{Z}$'dir. $0 < k \le n$ olan çift $k$ sayıları için çekirdek $\mathbb{Z}$'dir ve $\delta^{k-1}$'in görüntüsü $2 \mathbb{Z}$'dir, dolayısıyla $H^k \cong \mathbb{Z}/2$'dir. $k < n$ olan $k$ tek sayıları için $\delta^k$ dönüşümü birebirdir, dolayısıyla $H^k = 0$'dır. $k = n$ tek sayı iken çekirdek $\mathbb{Z}$'dir ve $\delta^{n-1} = 0$'ın görüntüsü $0$'dır, dolayısıyla $H^n \cong \mathbb{Z}$'dir. $\mathbb{Z}/2$ katsayılarıyla her $\delta^k$ dönüşümü $0$ ya da $2 = 0$'dır, dolayısıyla her grup $\mathbb{Z}/2$'dir. @prop:coh-cellular gereğince bunlar tekil gruplardır.
:::

Evrensel katsayı teoremi aynı grupları (@fig:coh-rpn-table) homolojiden verir: $H_0 = \mathbb{Z}$, $k < n$ olan $k$ tek sayıları için $H_k = \mathbb{Z}/2$, $n$ tek sayı iken $H_n = \mathbb{Z}$ ve öteki durumlarda $0$.

::: figure fig:coh-rpn-table {fig=g5-coh-rpn-table width=0.9}
Satırlarda $1 \le n \le 6$ ve sütunlarda $0 \le k \le 6$ için (a)'da $H^k(\mathbb{R}P^n)$ ve (b)'de $H^k(\mathbb{R}P^n; \mathbb{Z}/2)$ grupları. (a)'da $\mathbb{Z}/2$ grupları çift derecelerdedir ve $n$ tek sayı iken en üst derecede bir $\mathbb{Z}$ grubu bulunur. (b)'de $k \le n$ olan her tablo hücresinde $\mathbb{Z}/2$ vardır.
:::

## Klein şişesi

$K$ Klein şişesinin Kısım 6.3'teki Delta kompleksini alın (@prop:shom-klein). Bir $v$ köşesi, $a$, $b$, $c$ olmak üzere üç ayrıtı ve iki üçgeni vardır ve sınırlar şunlardır:
$$ \partial \sigma = b - a + c , \qquad \partial \tau = a - c + b , \qquad \partial a = \partial b = \partial c = 0 . $$ {#eq:coh-klein-boundary}
Her ayrıt $v$'de başlayıp bittiğinden $v^*$'ın kosınırı $0$'dır. @eq:coh-klein-boundary eşitliklerinin duali şunu verir:
$$ \delta a^* = - \sigma^* + \tau^* , \qquad \delta b^* = \sigma^* + \tau^* , \qquad \delta c^* = \sigma^* - \tau^* . $$
Demek ki $H^0(K) \cong \mathbb{Z}$'dir. $x a^* + y b^* + z c^*$ kozincirinin kosınırı $(-x + y + z) \sigma^* + (x + y - z) \tau^*$'dır. $y + z = x$ ve $x + y = z$ olduğunda bir koçevrimdir. İki denklemi toplamak $2 y = 0$ verir, dolayısıyla $y = 0$ ve $z = x$'tir. Koçevrimler $\varphi = a^* + c^*$'ın katlarıdır (@fig:coh-klein). $1$ derecesinde $0$'dan başka kosınır yoktur, dolayısıyla $H^1(K) \cong \mathbb{Z}$'dir ve onu $\varphi$ üretir. $2$ derecesinde kosınırları $\tau^* - \sigma^*$ ve $\sigma^* + \tau^*$ gerer ve bunlar $\delta b^* - \delta a^* = 2 \sigma^*$'ı içerir. İndeksi $2$ olan bir alt grup oluştururlar, dolayısıyla $H^2(K) \cong \mathbb{Z}/2$'dir ve onu $\sigma^*$'ın sınıfı üretir.

Homoloji $H_1(K) \cong \mathbb{Z} \oplus \mathbb{Z}/2$ ve $H_2(K) = 0$'dır. Evrensel katsayı teoremi $H^1(K) \cong \operatorname{Hom}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}$ ve $H^2(K) \cong \operatorname{Ext}(\mathbb{Z} \oplus \mathbb{Z}/2, \mathbb{Z}) \cong \mathbb{Z}/2$, yani aynı yanıtı verir.

::: figure fig:coh-klein {fig=g5-coh-klein width=0.9}
Kenarları yapıştırılmış ve $c$ köşegeniyle $\sigma$ ve $\tau$ üçgenlerine kesilmiş bir kare olarak Klein şişesi. (a) $a$'yı ve $c$'yi birer kez kesen ve $b$'yi kesmeyen bir eğri olarak çizilmiş $\varphi = a^* + c^*$ koçevrimi. $a$ çevrimi üzerindeki değeri $1$ olduğundan bir kosınır değildir. (b) $\sigma^*$ kozinciri. Kosınır olmayan bir koçevrimdir, ama iki katı $\delta b^* - \delta a^*$ kosınırıdır.
:::

## Mercek uzayları

$L(m, r)$ mercek uzayının, $0, 1, 2, 3$ boyutlarının her birinde bir hücresi olan bir CW yapısı vardır (@prop:cw-lens). Kısım 8.4 onun hücresel sınırlarını hesaplar: $d_1 = 0$, $d_2 = m$ ve $d_3 = 0$. Demek ki hücresel kozincir kompleksi şudur:
$$ \mathbb{Z} \xrightarrow{0} \mathbb{Z} \xrightarrow{m} \mathbb{Z} \xrightarrow{0} \mathbb{Z} , $$
ve kohomoloji şudur:
$$ H^0(L(m, r)) \cong \mathbb{Z} , \quad H^1(L(m, r)) = 0 , \quad H^2(L(m, r)) \cong \mathbb{Z}/m , \quad H^3(L(m, r)) \cong \mathbb{Z} . $$ {#eq:coh-lens}
Homoloji $\mathbb{Z}, \mathbb{Z}/m, 0, \mathbb{Z}$'dir ve @eq:coh-uct-z aynı grupları verir. $m = 2$ için bu, @eq:coh-rpn içindeki gibi $\mathbb{R}P^3 = L(2, 1)$'dir. Gruplar $r$'ye bağlı değildir.

## Homoloji serbest olduğunda

::: proposition prop:coh-free-case (Homolojisi serbest olan uzaylar) {lean="none: the statement uses singular cohomology, which Mathlib does not have"}
$X$, her $H_n(X)$ grubu serbest ve rankı sonlu bir $b_n$ sayısı olan bir uzay olsun. O zaman her $G$ değişmeli grubu ve her $n$ için şu geçerlidir:
$$ H^n(X; G) \cong \operatorname{Hom}(H_n(X), G) \cong G^{b_n} . $$
$z_1, \dots, z_{b_n}$, sınıfları $H_n(X)$'in bir tabanını oluşturan çevrimler ise, $i = j$ için $\varphi_j(z_i) = 1$, öteki durumlarda $0$ olan $\varphi_1, \dots, \varphi_{b_n}$ koçevrimleri vardır. Bunların sınıfları $H^n(X)$'in bir tabanını oluşturur.
:::

::: proof
$H_{n-1}(X)$ grupları serbesttir, dolayısıyla @prop:coh-ext-cyclic gereğince $\operatorname{Ext}(H_{n-1}(X), G) = 0$'dır. O zaman @thm:coh-uct $\operatorname{ev} \colon H^n(X; G) \cong \operatorname{Hom}(H_n(X), G)$ verir. Ayrıca $\operatorname{Hom}(\mathbb{Z}^{b_n}, G) \cong G^{b_n}$'dir. $G = \mathbb{Z}$ için $\psi_j \colon H_n(X) \to \mathbb{Z}$ dual taban olsun; $\psi_j[z_i]$, $i = j$ için $1$, öteki durumlarda $0$'dır. $\operatorname{ev}$ bir izomorfizma olduğundan $\operatorname{ev}[\varphi_j] = \psi_j$ olan $\varphi_j$ koçevrimleri vardır ve sınıfları bir taban oluşturur.
:::

Önerme kürelere, $H^* \cong \mathbb{Z}, \mathbb{Z}^{2 g}, \mathbb{Z}$ olan $M_g$ yüzeylerine (@prop:cell-surfaces) ve $k \le 2 n$ olan çift $k$ sayıları için $H^k(\mathbb{C}P^n) \cong \mathbb{Z}$, öteki durumlarda $0$ olan $\mathbb{C}P^n$'ye (@prop:cell-cpn) uygulanır. Bu örneklerde kohomoloji yeni grup vermez; Bölüm 10 onun çarpımını ekler.

::: check chk:coh-computations
1. Bütün $k$'ler için $H^k(\mathbb{R}P^5)$ ve $H^k(\mathbb{R}P^6)$'yı bulun.
2. Bütün $k$'ler için $H^k(L(6, 1); \mathbb{Z}/4)$'ü bulun.
3. Yönlendirilemeyen $N_3$ yüzeyinin $H^1$ ve $H^2$ gruplarını $H_1(N_3) \cong \mathbb{Z}^2 \oplus \mathbb{Z}/2$ ve $H_2(N_3) = 0$'dan bulun.
:::
