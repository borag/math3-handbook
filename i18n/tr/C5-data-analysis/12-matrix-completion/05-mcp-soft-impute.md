---
title: "Soft-impute"
source: content/C5-data-analysis/12-matrix-completion/05-mcp-soft-impute.md
source_hash: "ffeb749b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Veri gürültülüdür ve rakamlar düşük ranka yalnızca yakındır. Bu yüzden $Z$'nin örneklerle uyuşmasını istemeyiz. Lassonun uyum ile 1-norm arasında yaptığı gibi, uyum ile nükleer norm arasında bir denge kurarız.

## Yöntem

$\lambda > 0$ için şöyle olsun:
$$ f(Z) = \tfrac12 \lVert P_\Omega(Y - Z) \rVert_F^2 + \lambda \lVert Z \rVert_* . $$ {#eq:mcp-objective}
Bu fonksiyon dışbükeydir ve bir minimum noktası vardır, çünkü $f(Z) \ge \lambda \lVert Z \rVert_*$ sınırsız büyür. En küçük değeri için $f^*$ yazın.

::: definition def:mcp-soft-impute (Soft-impute)
$Y \in \mathbb{R}^{m \times n}$, $\Omega$ bir konum kümesi ve $\lambda > 0$ olsun. Bir $Z_0$ matrisinden başlayıp şu adımı yineleyen yönteme **soft-impute** denir:
$$ Z_{k+1} = \mathcal{D}_\lambda \big( P_\Omega(Y) + P_{\Omega^\perp}(Z_k) \big) . $$
:::

::: lean def:mcp-soft-impute
:::

Her adım gizli elemanları şimdiki tahminle doldurur ve dolu matrisin tekil değerlerini eşikler. $Z = 0$'da ilk adım $\mathcal{D}_\lambda(P_\Omega(Y))$'dir; bu, $\lambda \ge \lambda_{\max} = \lVert P_\Omega(Y) \rVert_2$ olduğunda $0$'dır. Demek ki $0$, daha büyük bütün cezalar için bir sabit nokta ve minimum noktasıdır.

::: theorem thm:mcp-soft-impute (Soft-impute amaç fonksiyonunu azaltır) {lean="none: this library has the descent only under a hypothesis on thresholding that it does not prove yet"}
$(Z_k)$, soft-impute'un herhangi bir $Z_0$'dan başlayan yinelemeleri olsun. O zaman şunlar geçerlidir:

1. her $k$ için $f(Z_{k+1}) \le f(Z_k) - \frac12 \lVert Z_{k+1} - Z_k \rVert_F^2$;
2. $\sum_{k \ge 0} \lVert Z_{k+1} - Z_k \rVert_F^2 \le 2 (f(Z_0) - f^*)$;
3. adımın bir sabit noktası $f$'yi minimize eder; $(Z_k)$'nin limit noktaları vardır ve her biri $f$'yi minimize eder.
:::

::: proof
*Madde 1.* $A_k = P_\Omega(Y) + P_{\Omega^\perp}(Z_k)$ ve $Q_k(Z) = \frac12 \lVert A_k - Z \rVert_F^2 + \lambda \lVert Z \rVert_*$ koyun. $A_k - Z$'nin iki parçasından biri $\Omega$ üzerinde, öteki $\Omega$ dışındadır, dolayısıyla şu geçerlidir:
$$ Q_k(Z) = f(Z) + \tfrac12 \lVert P_{\Omega^\perp}(Z_k - Z) \rVert_F^2 \ge f(Z) , \qquad Q_k(Z_k) = f(Z_k) . $$
@thm:mcp-svt gereğince $Z_{k+1}$, $Q_k$'yi minimize eder ve @prop:prox-characterization gereğince $G = A_k - Z_{k+1} \in \lambda \partial \lVert Z_{k+1} \rVert_*$'dır. Dolayısıyla $\lambda \lVert Z \rVert_* \ge \lambda \lVert Z_{k+1} \rVert_* + \langle G, Z - Z_{k+1} \rangle$, öte yandan $\frac12 \lVert A_k - Z \rVert_F^2 = \frac12 \lVert G \rVert_F^2 - \langle G, Z - Z_{k+1} \rangle + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$ olur. Toplamak $Q_k(Z) \ge Q_k(Z_{k+1}) + \frac12 \lVert Z - Z_{k+1} \rVert_F^2$ verir. $Z = Z_k$'de şu çıkar:
$$ f(Z_k) = Q_k(Z_k) \ge Q_k(Z_{k+1}) + \tfrac12 \lVert Z_k - Z_{k+1} \rVert_F^2 \ge f(Z_{k+1}) + \tfrac12 \lVert Z_k - Z_{k+1} \rVert_F^2 . $$

*Madde 2.* Madde 1'i $k = 0, \dots, K - 1$ üzerinden toplayın ve $f(Z_K) \ge f^*$ eşitsizliğini kullanın.

*Madde 3.* $Z = \mathcal{D}_\lambda(P_\Omega(Y) + P_{\Omega^\perp}(Z))$ olduğunda $Z$ bir sabit noktadır. @thm:mcp-svt ve @prop:prox-characterization gereğince bu, ancak ve ancak $P_\Omega(Y - Z) \in \lambda \partial \lVert Z \rVert_*$ ise geçerlidir. $f$'nin birinci teriminin gradyanı $-P_\Omega(Y - Z)$'dir, dolayısıyla bu, @prop:cvxf-subdifferential-rules gereğince $0 \in \partial f(Z)$ demektir ve @prop:cvxf-optimality-subgradient gereğince $Z$, $f$'yi minimize eder. Madde 1 gereğince $\lambda \lVert Z_k \rVert_* \le f(Z_0)$'dır, dolayısıyla yinelemeler sınırlıdır ve limit noktaları vardır. $Z_{k_j} \to \bar Z$ olsun. $T$ adımı süreklidir, çünkü $\mathcal{D}_\lambda$, @thm:prox-firmly-nonexpansive gereğince sıkıca genişlemeyendir. Madde 2 gereğince $Z_{k_j + 1} - Z_{k_j} \to 0$'dır, dolayısıyla $T(\bar Z) = \lim T(Z_{k_j}) = \lim Z_{k_j + 1} = \bar Z$ olur, yani $\bar Z$ bir sabit noktadır.
:::

## Cezalardan oluşan bir yol

En iyi $\lambda$ önceden bilinmez. Azalan bir ceza dizisi için çözeriz ve her çalıştırmayı bir öncekinin çözümünden başlatırız. Büyük bir $\lambda$'daki çözümün rankı düşüktür, dolayısıyla ilk çalıştırmalar ucuzdur.

::: algorithm alg:mcp-soft-impute (Bir yol boyunca soft-impute)
Girdi: $Y$ ve $\Omega$'nın maskesi, $\lambda_1 > \dots > \lambda_L$ cezaları, bir $\varepsilon$ toleransı ve bir $K$ adım sınırı.
1. $Z \leftarrow 0$
2. $l = 1, \dots, L$ için: eski $Z$ ile $\lVert Z' - Z \rVert_F^2 \le \varepsilon \lVert Z \rVert_F^2$ olana ya da $K$ adım yapılana kadar $Z' \leftarrow \mathcal{D}_{\lambda_l}(P_\Omega(Y) + P_{\Omega^\perp}(Z))$, sonra $Z \leftarrow Z'$ adımlarını yineleyin
3. $Z_{\lambda_1}, \dots, Z_{\lambda_L}$ çözümlerini döndürün
:::

`complete` paketinin `SoftImpute` fonksiyonu 2. adımı bir ceza için çalıştırır. Döngüsü şöyledir:

```go file=examples/C5/complete/complete.go region=mcp-soft-impute
Zn, k, nuc := SVT(Fill(Y, M, Z), lam)
res.Objs = append(res.Objs, Objective(Y, M, Zn, lam, nuc))
d, z := 0.0, 0.0
for i, row := range Zn {
    for j, v := range row {
        d += (v - Z[i][j]) * (v - Z[i][j])
        z += Z[i][j] * Z[i][j]
    }
}
Z = Zn
res.Steps, res.Rank = it, k
if d <= tol*z {
    break
}
```

`Fill`, $P_\Omega(Y) + P_{\Omega^\perp}(Z)$'yi oluşturur; `Path` ise $\varepsilon = 10^{-9}$ ve $K = 2000$ ile, $j = 1, \dots, 14$ için $\lambda_j = \lambda_{\max} \, 0.7^j$ cezalarını çalıştırır.

## Rakamlar

@sec:mcp-opening kısmındaki rakamları $f = \frac12$'de, her sütunun gözlenen elemanlarının ortalamalarıyla merkezler ve merkezlenmiş matris olan $Y$'yi tamamlarız. O zaman $\lambda_{\max} = 308.75$'tir. @fig:mcp-soft-impute içindeki resimde soft-impute, $\lambda_7 = 25.43$'te $Z_0 = 0$'dan başlatılır. İlk değer $f(Z_1) = 152889.3$, en küçük değer $f^* = 142162.45$'tir ve çözümün rankı 48'dir. Amaç fonksiyonu, madde 1'in söylediği gibi, her adımda düşer ve fark 100 adımdan sonra $10^{-2}$'nin altına iner.

::: figure fig:mcp-soft-impute {fig=c5-mcp-soft-impute width=0.85}
Merkezlenmiş rakamlar üzerinde $f = \frac12$ ve $\lambda_7 = 25.43$ iken $Z_0 = 0$'dan başlayan soft-impute'un $f(Z_k) - f^*$ farkı, logaritmik ölçekte.
:::

Yol boyunca 14 çalıştırmanın tümü birlikte 257 adım sürer ve sıcak başlangıçlar çalıştırmaların çoğunu kısaltır. @fig:mcp-path içindeki resim, ortalama karesel hatanın karekökünü gri düzeyi cinsinden gösterir. $\lambda_1 = 216.13$'te çözümün rankı 4, gizli elemanlardaki hatası 4.014'tür; sütun ortalamalarınınki 4.332'dir. $\lambda_3 = 105.90$'da rankı 16, hatası 3.412'dir. $\lambda_{14} = 2.09$'da rankı 57, gizli elemanlardaki hatası 3.171, gözlenenlerdeki hatası 0.066'dır. Küçük cezalar örneklere neredeyse tam olarak uyar, ama gizli elemanlarda az şey kazandırır, çünkü rakamlar düşük ranklı değildir.

::: figure fig:mcp-path {fig=c5-mcp-path width=0.85}
$f = \frac12$'de yol boyunca, rakamların gizli ve gözlenen elemanlarında soft-impute'un ortalama karesel hatasının karekökü, logaritmik ölçekteki $\lambda$'ya karşı. Kesikli doğru sütun ortalamalarıdır.
:::

Simüle edilmiş bir matris farklı davranır. $M = A B^{\mathsf T}$, $200 \times 200$ boyutlu ve 5 ranklı olsun; $A$ ve $B$'nin standart normal elemanları 5 tohumuyla çekilmiş olsun; onu $q = 0.4$'te 6 tohumlu maskeyle gözleyin. Bu, 16015 elemanı tutar; bu sayı, $5 \cdot 395 = 1975$ olan serbestlik derecesinin sekiz katıdır. $\varepsilon = 10^{-12}$ ile $\lambda_{\max} 0.7^j$ yolu boyunca bütün matrisin bağıl hatası $j = 14$'te $1.0 \times 10^{-2}$, $j = 30$'da $3.7 \times 10^{-5}$'tir. $\lambda \to 0$ iken çözümler @eq:mcp-nuclear-min probleminin bir çözümüne yaklaşır ve küçük hata, burada bu çözümün $M$ olduğunu söyler.

::: check chk:mcp-soft-impute
1. $\lambda \ge \lVert P_\Omega(Y) \rVert_2$ olduğunda $Z = 0$'ın soft-impute'un bir sabit noktası olduğunu gösterin.
2. @thm:mcp-soft-impute teoreminin 2. maddesinden neden $\lVert Z_{k+1} - Z_k \rVert_F \to 0$ çıkar?
3. $\lambda \to 0$ iken gözlenen elemanlardaki hata neden 0'a gider de gizli elemanlardaki hata gitmez?
:::
