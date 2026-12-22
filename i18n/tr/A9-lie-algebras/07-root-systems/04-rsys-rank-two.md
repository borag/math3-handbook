---
title: "Rank 2"
source: content/A9-lie-algebras/07-root-systems/04-rsys-rank-two.md
source_hash: "1e39ca3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Şimdi dört resmin, rankı $2$ olan bütün resimler olduğunu ispatlarız. İki komşudan başlar, geri kalanını aynalara ürettiririz.

## Teorem

$A_1 \times A_1$, $A_2$, $B_2$ ve $G_2$ adlarını, @ex:rsys-four örneğindeki $R_2$, $R_3$, $R_4$ ve $R_6$ kök sistemleri için ve onlara izomorf olan her kök sistemi için yazarız.

::: theorem thm:rsys-rank-two (Rankı 2 olan kök sistemleri) {lean="none: a classification of the root systems of rank 2; Mathlib does not state it"}
Rankı $2$ olan her kök sistemi $A_1 \times A_1$, $A_2$, $B_2$ ve $G_2$'den tam olarak birine izomorftur. Bunların $4$, $6$, $8$ ve $12$ kökü vardır.
:::

::: proof
Kök sayıları birbirinden farklıdır, dolayısıyla dördünden hiçbir ikisi izomorf değildir. $\Phi$, bir $E$ düzleminde bir kök sistemi olsun.

*En küçük açı.* $\Phi$, $E$'yi gerdiğinden orantılı olmayan iki kök içerir. $\theta$, böyle iki kök arasındaki en küçük açı olsun. $\alpha$ ve $\beta$, $90^\circ$'den büyük bir açı oluşturuyorsa $\alpha$ ve $-\beta$ daha küçük bir açı oluşturur. Demek ki $\theta \leq 90^\circ$'dir. @prop:rsys-pairs gereğince $\theta$; $90^\circ$, $60^\circ$, $45^\circ$ ya da $30^\circ$'dir. Demek ki $m \in \{2, 3, 4, 6\}$ olmak üzere $\theta = 180^\circ/m$'dir. $\alpha$ ve $\beta$, aralarındaki açı $\theta$ olan kökler olsun ve uzunluklar farklıysa kısa olan $\alpha$ olsun. $E$'de ortonormal koordinatları, $\alpha$'nın yönü $0$, $\beta$'nın yönü $\theta$ olacak biçimde seçeriz.

*$\theta$'nın bütün katları ortaya çıkar.* $\gamma$ ve $\delta$, $(k - 1)\theta$ ve $k\theta$ yönlerinde kökler olsun. O zaman $-s_\delta(\gamma)$ bir köktür. $-s_\delta$ dönüşümü, $\delta$'nın gerdiği doğruya göre yansımadır. Demek ki yeni kökün yönü $(k + 1)\theta$, uzunluğu $\gamma$'nın uzunluğudur. $\alpha$ ve $\beta$ ile başlar ve bu adımı yineleriz. Demek ki her $k\theta$ yönünde bir kök vardır. Çift sayı olan $k$ için uzunluğu $\alpha$'nınki olan bir kök, tek sayı olan $k$ için uzunluğu $\beta$'nınki olan bir kök bulduk.

*Başka kök yoktur.* $0 \leq k < 2m$ olan $k\theta$ yönleri çemberi, açısı $\theta$ olan yaylara böler. Yönü bir yayın kesin olarak içinde olan bir kök, yayın ucundaki bir kökle $\theta$'dan küçük bir açı oluştururdu. Bu, $\theta$'nın seçimiyle çelişir. (R2) gereğince her yön yalnızca bir kök içerir. Demek ki $\Phi$'nin, bulduğumuz yönler ve uzunluklarla, $2m$ kökü vardır.

*Uzunluklar.* $m = 2$ için $\alpha \mapsto \varepsilon_1$ ve $\beta \mapsto \varepsilon_2$ olan doğrusal dönüşüm, $\Phi = \{\pm\alpha, \pm\beta\}$'yı $R_2$'ye gönderir ve iki tarafta da bütün eşleme sayıları $0$ ya da $\pm2$'dir. Demek ki bu bir izomorfizmadır. $m = 3, 4, 6$ için @prop:rsys-pairs önermesinin tablosu, $\beta$'nın uzunluğunun $\alpha$'nınkine oranı olarak $1$, $\sqrt2$, $\sqrt3$ verir. $\alpha$'nın uzunluğu $1$ olacak biçimde pozitif bir sayıyla çarparız. O zaman $\Phi$, $R_m$'dir. Ölçekleme eşleme sayılarını korur, dolayısıyla $\Phi$, $R_m$'ye izomorftur.
:::

::: example ex:rsys-square-run ($m = 4$ için ikinci adım)
$\alpha = \varepsilon_1$ ve $\beta = \varepsilon_1 + \varepsilon_2$ ile başlayın; demek ki $\theta = 45^\circ$'dir. $\langle\varepsilon_1, \beta\rangle = 1$ olduğundan $s_\beta(\varepsilon_1) = \varepsilon_1 - \beta = -\varepsilon_2$'dir. Yeni kök, yönü $90^\circ$ olan $-s_\beta(\varepsilon_1) = \varepsilon_2$'dir. Aynı biçimde $\beta$ ve $\varepsilon_2$, $-s_{\varepsilon_2}(\beta) = -\varepsilon_1 + \varepsilon_2$'yi verir. Sonraki dört adım şunları verir:
$$ -\varepsilon_1, \quad -\varepsilon_1 - \varepsilon_2, \quad -\varepsilon_2, \quad \varepsilon_1 - \varepsilon_2 . $$
Bir adım daha yeniden $\varepsilon_1$'i verir ve çember kapanır. Kısa ve uzun kökler dönüşümlü gelir ve @fig:rsys-b2 içindeki sekiz kökü bulmuş oluruz.
:::

İspat aksiyomları nerede kullandı? (R1), orantılı olmayan iki kökü ve en küçük bir açıyı verdi. (R2), bir yöndeki kökleri biricik kıldı. (R3) yeni kökleri verdi. (R4) yalnızca tablo aracılığıyla girdi ve $m$'yi dört değerle sınırlar.

(R4) olmadan ne kalır? Yansımalar yine her $k\theta$ yönünde bir kök verir ve $\theta$'nın seçimi gereği aralarında hiç kök yoktur. $-\alpha$'nın yönü $180^\circ$ olduğundan, bir $m \geq 2$ tam sayısı için $\theta = 180^\circ/m$ elde ederiz. Böyle her $m$ ortaya çıkar. Yönleri $k \cdot 180^\circ/m$ ve uzunlukları $1$ olan $2m$ vektörü alın. Bunlar (R1) ve (R2)'yi, bütün uzunluklar eşit olduğundan @ex:rsys-four örneğindeki hesap gereğince (R3)'ü de sağlar. $m = 5$ için düzgün bir beşgenin köşelerine ve karşıt noktalara giderler. İki komşu $36^\circ$'lik bir açı oluşturur ve $2\cos36^\circ = 1.618\ldots$ bir tam sayı değildir. Demek ki (R4) bu kümeyi dışlar.

@fig:rsys-g2 en büyük sistemi gösterir. Altı kısa kök $A_2$'deki gibi bir altıgen oluşturur, altı uzun kök de öyle. İkinci altıgenin boyu birincininkinin $\sqrt3$ katıdır ve ikinci altıgen $30^\circ$ döndürülmüştür.

::: figure fig:rsys-g2 {fig=a9-rsys-g2 width=0.62}
$G_2$'nin iki altıgen üzerindeki on iki kökü, @ex:rsys-g2-coordinates örneğinin $\alpha_1$ (kısa) ve $\alpha_2$ (uzun) kökleriyle birlikte; bu ikisi Kısım 7.5 anlamında basittir. Dıştaki altıgenin köşeleri uzun kökler, içtekinin köşeleri kısa köklerdir.
:::

::: example ex:rsys-g2-coordinates (Üç koordinatla $G_2$)
$\mathbb{R}^3$'ün $x_1 + x_2 + x_3 = 0$ düzleminde, $i \neq j$ olan altı $\varepsilon_i - \varepsilon_j$ vektörünü ve $\{i, j, k\} = \{1, 2, 3\}$ olan altı $\pm(2\varepsilon_i - \varepsilon_j - \varepsilon_k)$ vektörünü alın. İlk altısı için $(\alpha, \alpha) = 2$, ötekiler için $4 + 1 + 1 = 6$'dır. Demek ki uzunlukların oranı $\sqrt3$'tür.

Bu neden $R_6$ sistemidir? İlk altı vektör $A_2$'nin altıgenidir. Ötekiler için şöyle yazarız:
$$ 2\varepsilon_i - \varepsilon_j - \varepsilon_k = (\varepsilon_i - \varepsilon_j) + (\varepsilon_i - \varepsilon_k) . $$
İki terimin iç çarpımı $1$'dir, dolayısıyla açıları $60^\circ$'dir ve altıgende komşudurlar. Toplamları ikisinin tam ortasındadır ve uzunluğu onlarınkinin $\sqrt3$ katıdır. Negatiflerle birlikte bu, altı boşluğun hepsini doldurur, dolayısıyla küme bir dönme ve bir ölçek farkıyla $R_6$'dır.

$\alpha_1 = \varepsilon_1 - \varepsilon_2$ ve $\alpha_2 = -2\varepsilon_1 + \varepsilon_2 + \varepsilon_3$ için şunu elde ederiz:
$$ \langle\alpha_1, \alpha_2\rangle = \frac{2 \cdot (-3)}{6} = -1, \qquad \langle\alpha_2, \alpha_1\rangle = \frac{2 \cdot (-3)}{2} = -3 . $$
Demek ki $\alpha_1$ kısadır, $\alpha_2$ uzundur ve açı $150^\circ$'dir. Bütün koordinatlar tam sayıdır; bu, bir bilgisayara yardımcı olur.
:::

::: pitfall pit:rsys-g2-two-hexagons
$G_2$'nin kısa kökleri bir $A_2$ kök sistemi oluşturur, uzun kökleri de öyle. Ama $G_2$ birbirinden bağımsız iki parçadan oluşmaz. Bir kısa ve bir uzun kökün açısı $30^\circ$, $90^\circ$ ya da $150^\circ$'dir, dolayısıyla birçoğu birbirine ortogonal değildir.
:::

## Farklı cebirlerden aynı resim

Teoremle kök sistemlerini sayarak karşılaştırabiliriz. $\mathfrak{so}_5$'in kökleri de $\mathfrak{sp}_4$'ün kökleri de rankı $2$ olan, sekiz köklü bir kök sistemi oluşturur. Demek ki hiçbir dönüşüm seçmeden, bunlar izomorftur. Bölüm 9, kök sistemleri izomorf olan, $\mathbb{C}$ üzerinde yarı basit iki cebirin izomorf olduğunu gösterir. Oradaki ispat, Bölüm 9'un ispatsız ifade ettiği Serre teoremini kullanır.

Rankı $2$ olan bir kök sisteminin dualinin kök sayısı aynıdır. Demek ki dördünün her biri kendi dualine izomorftur. $B_2$ ve $G_2$'de uzun köklerin eş kökleri kısadır.

::: check chk:rsys-rank-two
1. Rankı $2$ olan bir kök sistemi, açısı $135^\circ$ olan iki kök içerir. Bu hangi sistemdir?
2. Rankı $2$ olan hangi kök sistemlerinde birbirine ortogonal iki kök vardır?
3. $\mathbb{C}$ üzerinde yarı basit bir Lie cebirinin, boyutu $2$ olan maksimal bir toral alt cebiri vardır. Cebirin olanaklı boyutları nelerdir?
:::
