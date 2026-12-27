---
title: Parçalanma cisimlerinin tekliği
source: content/A5-galois-theory/02-splitting-fields/05-splf-unique.md
source_hash: "30dcaacb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kronecker kurulumu bazı seçimler yapar: önce hangi indirgenemez çarpanı kullanacağımızı ve hangi köke $\alpha_1$ diyeceğimizi seçeriz. $\mathbb{Q}$ üzerinde kökleri $\mathbb{C}$ içinde de alabiliriz. Bu kısım, bütün bu seçimlerin izomorf cisimler verdiğini gösterir. İspatta @thm:splf-extension her kök için bir kez, şu üç adımla uygulanır:

1. $f$'nin derecesi en az 2 olan bir $p$ indirgenemez çarpanının bir $\alpha$ kökünü ekleyin;
2. $\sigma$'yı, @thm:splf-extension ile $K(\alpha)$ cismine, en çok $\deg p$ yoldan biriyle genişletin;
3. $[L : K(\alpha)]$ derecesi daha küçük olduğundan, daha büyük $K(\alpha)$ taban cismi üzerinde $L$'ye tümevarım uygulayın.

::: theorem thm:splf-uniqueness (Parçalanma cisimlerinin tekliği)
$\sigma \colon K \to K'$ bir cisim izomorfizması ve $f \in K[x]$ derecesi en az 1 olan bir polinom olsun. $L$, $f$'nin $K$ üzerindeki bir parçalanma cismi ve $L'$, $f^\sigma$'nın $K'$ üzerindeki bir parçalanma cismi olsun. O zaman:

1. $\sigma$, bir $L \to L'$ izomorfizmasına genişler;
2. $\sigma$'yı genişleten $L \to L'$ izomorfizmalarının sayısı en çok $[L : K]$ olur;
3. $f^\sigma$'nın $L'$ içindeki kökleri farklıysa bu sayı $[L : K]$ olur.
:::

::: proof
$[L : K]$ üzerinde tümevarım uygulayalım. $[L : K] = 1$ ise $L = K$ olur ve $f$, $K$ üzerinde $c\prod(x - \alpha_i)$ biçiminde parçalanır. O zaman $f^\sigma = \sigma(c)\prod(x - \sigma(\alpha_i))$ da $K'$ üzerinde parçalanır. $L'$, $K'$ üzerinde $\sigma(\alpha_i)$ kökleriyle üretildiği için $L' = K'$ olur. Böylece tek genişleme $\sigma$'nın kendisidir ve üç madde de doğrudur.

$[L : K] > 1$ olsun. $L$ köklerle üretildiği için $f$'nin $L$ içindeki köklerinden en az biri $K$ içinde değildir. Böyle bir kökün minimal polinomu $p$, $f$'nin derecesi $d \geq 2$ olan indirgenemez bir çarpanıdır. $p$'nin bir $\alpha \in L$ kökünü seçin. $p^\sigma$ polinomu $f^\sigma$'yı böler, bu yüzden $L'$ üzerinde parçalanır (@prop:splf-split-factors). Onun $L'$ içindeki farklı kökleri $\alpha'_1, \dots, \alpha'_r$ olsun. Böylece $1 \le r \le d$ olur.

@thm:splf-extension gereğince her $\alpha'_j$, $\sigma$'yı genişleten bir $\tau_j \colon K(\alpha) \to K'(\alpha'_j)$ izomorfizması verir. Şimdi $L$, $K(\alpha)$ üzerinde aynı köklerle üretildiği için $f$'nin $K(\alpha)$ üzerindeki bir parçalanma cismidir. Aynı biçimde $L'$, $K'(\alpha'_j)$ üzerinde $f^{\tau_j} = f^\sigma$ polinomunun bir parçalanma cismidir. Kule yasasına göre $[L : K(\alpha)] = [L : K]/d < [L : K]$ olur. Bu yüzden tümevarım varsayımı gereğince her $\tau_j$, bir $L \to L'$ izomorfizmasına genişler ve bu, 1. maddeyi ispatlar. Ayrıca en çok $[L : K]/d$ yoldan genişler. $f^\sigma$'nın kökleri farklıysa eşitlik sağlanır.

$\sigma$'yı genişleten her $\rho \colon L \to L'$ izomorfizması $\alpha$'yı $p^\sigma$'nın bir köküne gönderir, dolayısıyla tek bir $\tau_j$'yu genişletir. Bu yüzden $\sigma$'nın genişlemelerinin sayısı en çok şu kadardır:
$$ r \cdot \frac{[L : K]}{d} \le d \cdot \frac{[L : K]}{d} = [L : K] . $$
$f^\sigma$'nın kökleri farklıysa çarpanı $p^\sigma$'nın kökleri de farklıdır. O zaman $r = d$ olur, yukarıdaki her sayım bir eşitliktir ve sayı $[L : K]$ olur.
:::

::: lean thm:splf-uniqueness
:::

::: corollary cor:splf-unique-over-k (Aynı cisim üzerindeki parçalanma cisimleri)
$f \in K[x]$ polinomunun $K$ üzerindeki herhangi iki parçalanma cismi $L_1$ ve $L_2$, $K$'nin her elemanını sabit bırakan bir izomorfizmayla izomorftur.
:::

::: proof
$K' = K$ ve $\sigma$ birim dönüşüm alarak @thm:splf-uniqueness uygulanır; bu durumda $f^\sigma = f$ olur.
:::

::: lean cor:splf-unique-over-k
:::

Böylece, iki kopya arasındaki izomorfizmanın tek olmadığını aklımızda tutmak koşuluyla, $f$'nin $K$ üzerindeki parçalanma cisminden söz edebiliriz. $\mathbb{Q}$ üzerindeki $f$ için $\mathbb{C}$ içindeki kopyayı alırız.

::: example ex:splf-two-routes (x³ − 2'nin parçalanma cismine iki yol)
Kronecker kurulumu herhangi bir kökle başlayabilir. $\theta = \sqrt[3]{2}$ ile başlamak $\mathbb{Q} \subset \mathbb{Q}(\theta) \subset \mathbb{Q}(\theta, \omega)$ kulesini verir. $\omega\theta$ ile başlamak $\mathbb{Q} \subset \mathbb{Q}(\omega\theta) \subset \mathbb{Q}(\omega\theta, \theta)$ kulesini verir ve bu, $\mathbb{C}$ içinde aynı cisimdir. $x^3 - 2$ polinomunun soyut bir $t$ köküyle başlamak, @ex:splf-kronecker-cbrt2 içindeki $K_2$ cismini verir. Bu sonuç, $K_2 \cong \mathbb{Q}(\theta, \omega)$ olduğunu söyler. Teorem daha fazlasını söyler: $x^3 - 2$'nin kökleri farklı olduğu için tam olarak $6 = [K_2 : \mathbb{Q}]$ tane böyle izomorfizma vardır.
:::

Teoremin 2. maddesindeki sayım Galois teorisinin başlangıcıdır. $L' = L$ olduğunda $K$'yi sabit bırakan $L \to L$ izomorfizmaları bir grup oluşturur ve bu madde, grubun mertebesini sınırlar. Bu grup, bir sonraki kısmın konusudur.

::: pitfall pit:splf-not-canonical (İzomorfizma kanonik değildir)
İki parçalanma cismi izomorftur, ama tercih edilen bir izomorfizma yoktur. $\mathbb{Q}(\theta, \omega)$ cisminin $\mathbb{Q}$'yu sabit bırakan, kendisine altı izomorfizması vardır. Bunlardan herhangi biri, bir $K_2 \to \mathbb{Q}(\theta, \omega)$ izomorfizmasıyla bileşkelenince başka bir izomorfizma verir. Bu yüzden $K_2$ içindeki $x^3 - 2$'nin “o” $t$ kökü, belirli bir karmaşık küpköküne karşılık gelmez. Üçünden herhangi birine gönderilebilir.
:::

::: check chk:splf-unique
1. İspatta $L$ neden $f$'nin $K(\alpha)$ üzerindeki bir parçalanma cismidir?
2. $f = (x^2 - 2)^2$ olsun. $\mathbb{Q}$'yu sabit bırakan kaç $\mathbb{Q}(\sqrt 2) \to \mathbb{Q}(\sqrt 2)$ izomorfizması vardır? Sonucu teoremin sınırıyla karşılaştırın.
3. $\mathbb{F}_2$ üzerinde $x^2 + x + 1$ polinomunun parçalanma cismi $\mathbb{F}_4$'tür. $\mathbb{F}_2$'yi sabit bırakan kaç $\mathbb{F}_4 \to \mathbb{F}_4$ izomorfizması vardır?
:::
