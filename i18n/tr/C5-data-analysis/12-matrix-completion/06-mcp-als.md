---
title: "Alterne en küçük kareler"
source: content/C5-data-analysis/12-matrix-completion/06-mcp-als.md
source_hash: "3b8b23ec"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Soft-impute her adımda bir tekil değer ayrışımı gerektirir ve dolu $Z$ matrisini saklar. Bir film hizmetinin milyonlarca kullanıcısı vardır ve bu fazla gelir. $k$ ranklı bir matris $U V^{\mathsf T}$'dir ve çarpanlar yalnızca $(m + n) k$ sayı tutar. @eq:mcp-variational varyasyonel biçimi, onların üzerine hangi cezayı koyacağımızı söyler.

## Amaç fonksiyonu

::: definition def:mcp-als (Alterne en küçük kareler)
$Y$, $\Omega$ ve $\lambda > 0$, @eq:mcp-objective eşitliğindeki gibi ve $k \ge 1$ olsun. $U \in \mathbb{R}^{m \times k}$ ve $V \in \mathbb{R}^{n \times k}$ için şöyle olsun:
$$ F(U, V) = \tfrac12 \lVert P_\Omega(Y - U V^{\mathsf T}) \rVert_F^2 + \tfrac{\lambda}{2} \big( \lVert U \rVert_F^2 + \lVert V \rVert_F^2 \big) . $$ {#eq:mcp-als}
$V_0$'dan başlayıp şu iki adımı yineleyen yönteme **alterne en küçük kareler** (alternating least squares) ya da **ALS** denir: $U_{t+1}$, $F(\cdot, V_t)$'yi minimize eder, sonra $V_{t+1}$, $F(U_{t+1}, \cdot)$'yi minimize eder.
:::

::: lean def:mcp-als
:::

Sabit $V$ için $F(U, V)$ fonksiyonu, $U$'nun satırları üzerinden bir toplamdır. $\Omega_i = \{ j : (i, j) \in \Omega \}$ olsun; $V_i$, $V$'nin $j \in \Omega_i$ satırlarını, $y_i$ ise $j \in \Omega_i$ olan $Y_{ij}$ elemanlarını içersin.

::: proposition prop:mcp-als-ridge (Her satır bir ridge regresyonudur)
Sabit $V$ için $F(\cdot, V)$'nin minimum noktası tektir ve $i$ satırı şudur:
$$ u_i = (V_i^{\mathsf T} V_i + \lambda I)^{-1} V_i^{\mathsf T} y_i , $$
bu, $y_i$'nin $V_i$'nin satırları üzerine $\lambda$ cezalı ridge regresyonudur. Aynısı, sabit $U$ ile $V$ için, $Y$'nin satırlarının yerinde sütunlarıyla geçerlidir.
:::

::: lean prop:mcp-als-ridge
:::

İspat @exr:mcp-als-ridge alıştırmasıdır. Ridge regresyonu P2'nin @prop:ols-ridge-svd önermesidir ve bu cildin Bölüm 4'ü onu inceler. Örneği olmayan bir satır $u_i = 0$ alır.

::: algorithm alg:mcp-als (Alterne en küçük kareler)
Girdi: $Y$ ve $\Omega$'nın maskesi, $k$, $\lambda > 0$, bir $V_0 \in \mathbb{R}^{n \times k}$ başlangıcı ve adım sayısı $T$.
1. $T$ kez yineleyin:
2. her $i$ satırı için: $(V_i^{\mathsf T} V_i + \lambda I) u_i = V_i^{\mathsf T} y_i$ sistemini Cholesky ayrışımıyla çözün
3. her $j$ sütunu için: $(U_j^{\mathsf T} U_j + \lambda I) v_j = U_j^{\mathsf T} y^j$ sistemini çözün; $U_j$, $U$'nun $(i, j) \in \Omega$ olan $i$ satırları, $y^j$ ise $j$ sütununun gözlenen elemanlarıdır
4. $U$ ve $V$'yi ve $U V^{\mathsf T}$ tahminini döndürün
:::

Bir adım yaklaşık $|\Omega| k^2 + (m + n) k^3$ işleme mal olur. Satırlar bağımsızdır, dolayısıyla iş birçok makineye bölünebilir. `complete` paketinin `ALS` fonksiyonu algoritmayı izler ve 2. adımı `RidgeRows` yapar.

## Nükleer normla bağ

::: theorem thm:mcp-als-descent (ALS amaç fonksiyonunu azaltır)
$f$, aynı $\lambda$ ile @eq:mcp-objective olsun. O zaman şunlar geçerlidir:

1. $U_t$ ve $V_t$, $V_0$ başlangıcından $t$ turdan sonraki çarpanlar olmak üzere, her $t \ge 1$ için $F(U_{t+1}, V_{t+1}) \le F(U_{t+1}, V_t) \le F(U_t, V_t)$ olur, dolayısıyla $F(U_t, V_t)$ yakınsar;
2. bütün $U$ ve $V$ için $F(U, V) \ge f(U V^{\mathsf T}) \ge f^*$;
3. $f$'nin bir $\hat Z$ minimum noktası için $\operatorname{rank} \hat Z \le k$ ise $F$'nin en küçük değeri $f^*$'dır ve $\hat Z$'nin @thm:mcp-variational teoremindeki çarpanları ona ulaşır.
:::

::: proof
Madde 1: her yarım adım, bir çarpan sabitken $F$'yi öteki çarpan üzerinde minimize eder, dolayısıyla $F$'yi artırmaz; ayrıca $F \ge 0$'dır. Madde 2: @thm:mcp-variational teoreminin ispatı bütün $U$ ve $V$ için $\lVert U V^{\mathsf T} \rVert_* \le \frac12 (\lVert U \rVert_F^2 + \lVert V \rVert_F^2)$ olduğunu gösterir, dolayısıyla $F(U, V) \ge f(U V^{\mathsf T})$ olur. Madde 3: $\hat Z$'nin tekil değer ayrışımından alınan $U = [U_z \Sigma^{1/2}, 0]$ ve $V = [V_z \Sigma^{1/2}, 0]$ için @eq:mcp-variational içinde eşitlik geçerlidir, dolayısıyla $F(U, V) = f(\hat Z) = f^*$ olur.
:::

::: lean thm:mcp-als-descent
:::

Demek ki $k$ en az çözümün rankı kadarken, çarpanlar cinsinden problemin en küçük değeri dışbükey probleminkiyle aynıdır. Ama $F$ dışbükey değildir ve ALS, minimum noktası olmayan bir noktada durabilir. Ge, Lee ve Ma, rankı $r$, koşul sayısı $\kappa$ ve eşevreliliği $\mu$ olan simetrik $d \times d$ boyutlu bir $M = Z Z^{\mathsf T}$ matrisini inceledi. Örneklere, $r$ sütunlu $U$ ile ve $U$'nun normu büyük olan satırları üzerinde bir cezayla $U U^{\mathsf T}$'yi uydurdular. Her eleman bağımsız olarak, $\mu$, $r$ ve $\kappa$'nın bir polinomu ile $\log^2 d / d$'nin çarpımı mertebesinde bir $p$ olasılığıyla gözlenir. O zaman, yüksek olasılıkla, her yerel minimumun bir global minimum olduğunu ispatladılar [@ge2016]. Demek ki yerel yöntemler orada takılıp kalmaz; ama bu bölümdeki hiçbir şey bunu $F$ için ispatlamaz.

@fig:mcp-als içindeki resimde ALS, merkezlenmiş rakamlar üzerinde $f = \frac12$ ve $\lambda_3 = 105.90$'da çalıştırılır; orada soft-impute 16 ranklı bir çözüm ve $f^* = 406745.80$ verir. 20 $V_0$ başlangıcı, 1'den 20'ye kadar tohumların standart normal sayılarını içerir. $k = 12$ ile her çalıştırma 362.7 yakınında bir $F - f^*$ farkında durur: çarpanların sütunları 16 ranklı çözüm için çok azdır. $k = 16$ ile 100 adımdan sonraki fark yaklaşık $10^{-7}$ ile $2.9$ arasındadır, çünkü bazı çalıştırmalar bir düzlükte daha uzun kalır. $k = 20$ ile fark $3.6 \times 10^{-3}$ ile $8.7 \times 10^{-3}$ arasındadır.

::: figure fig:mcp-als {fig=c5-mcp-als width=0.85}
Merkezlenmiş rakamlar üzerinde $f = \frac12$ ve $\lambda = 105.90$'da alterne en küçük karelerin $F(U_t, V_t) - f^*$ farkı; $k = 12$, 16 ve 20 sütunla, her biri 20 rastgele başlangıçtan, logaritmik ölçekte.
:::

::: check chk:mcp-als
1. $V$ sabitken, $i$ satırının örneği yoksa $u_i$ nedir?
2. @eq:mcp-variational eşitliğinden $F(U, V) \ge f(U V^{\mathsf T})$ olduğunu gösterin.
3. $k = 16$ için rakamların çarpanları, 115008 elemana karşı kaç sayı tutar?
:::
