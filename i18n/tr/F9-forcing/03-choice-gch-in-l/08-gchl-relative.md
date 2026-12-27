---
title: ω₁'in bir alt kümesiyle L
source: content/F9-forcing/03-choice-gch-in-l/08-gchl-relative.md
source_hash: "c87ae2f1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbf{L}$'ye bir $A$ kümesi eklersek süreklilik hipotezi geçerli kalır mı? $A$, $\aleph_2$ tane gerçek sayıyı kodluyorsa geçerli kalması gerekmez. Bu yüzden $A$ küçük olsun: $\omega_1$'in bir alt kümesi. $\mathbf{L}[A]$ sınıfı ZFC'nin bir modelidir (@def:cstr-relative ve @thm:cstr-l-of-a). Bu modelde hangi kuvvetler vardır?

$\kappa \ge \omega_1$ kardinalleri için eski ispat işe yarar, çünkü $A \subseteq \kappa$ yerinde kalır. Zor durum $\kappa = \omega$ durumudur. Sayılabilir bir alt model $\omega_1$'in tamamını içeremez. Bu yüzden çöküş $A$'yı keser ve $L_\beta[A]$ yerine $L_\beta[A \cap \alpha]$ içine varırız. Çıkış yolu, bütün $(\alpha, \beta)$ ikililerini saymaktır.

## Parametreli yoğunlaşma

$\sigma(z)$, tek bir serbest değişkeni $z$ olan şu formül olsun. Bu formül, kuvvet kümesi aksiyomu olmadan ZF'nin aksiyomlarından oluşan sonlu bir listenin ve “her küme, en az bir $\alpha$ ordinali için $L_\alpha[z]$ içindedir” ifadesinin tümel evetlemesidir. Liste, @eq:cstr-sigma içindeki $\sigma$ için olduğu gibi, bu kez $\alpha \mapsto L_\alpha[z]$ fonksiyonu için seçilir. Bu fonksiyon, @thm:cstr-l-of-a teoreminin ispatı gereğince, $z$'yi içeren geçişken sınıflar için mutlaktır. Böylece Kısım 2.6'daki ispatlarla iki olgu elde ederiz.

1. $M$ geçişken bir küme, $z \in M$ ve $\sigma(z)$, $M$'de doğru ise, $\delta = M \cap \mathbf{Ord}$ limit ordinali için $M = L_\delta[z]$ olur.
2. Ordinallerden oluşan bir $A$ kümesi için $\mathbf{V} = \mathbf{L}[A]$ ise, her $\alpha$ ordinali için $A \in L_\delta[A]$ olan öyle bir $\delta > \alpha$ limit ordinali vardır ki $\sigma(A)$, $L_\delta[A]$ içinde doğrudur. Bu, @lem:cstr-reflection ile verilen yansımanın $L_\alpha[A]$ aşamaları için olan biçimidir.

::: theorem thm:gchl-l-of-a ($\omega_1$'in bir alt kümesiyle GCH)
$A \subseteq \omega_1$ ve $\mathbf{V} = \mathbf{L}[A]$ olsun. O zaman her sonsuz $\kappa$ kardinali için $2^\kappa = \kappa^+$ olur.
:::

::: proof
Seçim aksiyomu doğrudur (@thm:cstr-l-of-a).

*$\kappa \ge \omega_1$ durumu.* $B \subseteq \kappa$ olsun. $A, B \in L_\delta[A]$ olan ve $L_\delta[A]$ içinde $\sigma(A)$'nın doğru olduğu bir $\delta > \kappa$ alalım. @rem:lsk-downward-general gereğince, $\kappa \cup \{A, B\} \subseteq X$ ve $|X| = \kappa$ olan bir $X \preccurlyeq L_\delta[A]$ vardır. $\pi : X \to M$ çöküş olsun. $A$ ve $B$, $\kappa \subseteq X$ kümesinin alt kümeleri olduğundan $\pi(A) = A$ ve $\pi(B) = B$ olur. Bu yüzden $\sigma(A)$, $M$'de doğrudur ve olgu 1 gereğince $M = L_\beta[A]$ olur. Yine $|\beta| = |M| = \kappa$ olduğundan $B \in L_{\kappa^+}[A]$ olur. Bu kümenin büyüklüğü $\kappa^+$'dır, bu yüzden $2^\kappa \le \kappa^+$ olur.

*$\kappa = \omega$ durumu.* $x \subseteq \omega$ olsun. Her sayılabilir $\gamma > 0$ ordinali için $\omega$'dan $\gamma$ üzerine örten bir fonksiyon vardır. Her $\gamma$ için bir tane seçeriz. Bu fonksiyonlar bir küme oluşturur, bu yüzden hepsinin inşa mertebelerinin üstünde bir ordinal vardır. Olgu 2 gereğince öyle bir $\delta > \omega_1$ vardır ki $L_\delta[A]$; $x$'i, $A$'yı ve bütün bu fonksiyonları içerir ve $\sigma(A)$, $L_\delta[A]$ içinde doğrudur. $X \preccurlyeq L_\delta[A]$ sayılabilir ve $x, A \in X$ olsun.

@ex:gchl-collapse-omega-two örneğindeki gibi $\omega \subseteq X$ olur ve her sayılabilir $\gamma \in X$ ordinali $X$'in bir alt kümesidir: $\omega$'dan $\gamma$ üzerine örten bir fonksiyon $X$'tedir. Bu yüzden $X \cap \omega_1$ sayılabilir bir $\alpha$ ordinalidir. $\pi : X \to M$ çöküş olsun. O zaman şunlar geçerlidir:
$$ \pi(x) = x, \qquad \pi(A) = \{\pi(\gamma) : \gamma \in A \cap X\} = A \cap \alpha . $$
Bu yüzden $\sigma(A \cap \alpha)$ cümlesi $M$'de doğrudur ve olgu 1 gereğince sayılabilir bir $\beta$ için $M = L_\beta[A \cap \alpha]$ olur. Bu şunu gösterir:
$$ \mathcal{P}(\omega) \subseteq \bigcup_{\alpha, \beta < \omega_1} L_\beta[A \cap \alpha] . $$ {#eq:gchl-pairs}
$\aleph_1 \cdot \aleph_1 = \aleph_1$ tane $(\alpha, \beta)$ ikilisi vardır (@thm:crd-hessenberg) ve sağdaki kümelerin her biri sayılabilirdir. Bu yüzden birleşimin en çok $\aleph_1$ elemanı vardır (@thm:crd-union-bound) ve $2^{\aleph_0} = \aleph_1$ olur.
:::

Daha büyük bir $A$ kümesi için ne söylenebilir? $A \subseteq \omega_2$ için ispat, $2^\kappa = \kappa^+$ eşitliğini $\kappa \ge \omega_2$ için verir. $\kappa = \omega$ için ikililer artık sayılabilir ordinallerin alt kümelerini, yani $A$'nın çöküş altındaki görüntülerini içerir ve bunların sayısı fazla büyük olabilir. Gerçekten de bir $A \subseteq \omega_2$ kümesi için CH, $\mathbf{L}[A]$ içinde yanlış olabilir: ZFC'nin $\mathfrak{c} = \aleph_2$ olan her modelinde, $\aleph_2$ tane gerçek sayıyı listeleyen böyle bir $A$ kümesi vardır.

## L[a]'nın ω₁'i

Şimdi $a$ bir gerçek sayı olsun. $a$, $\omega$'nın, dolayısıyla $\omega_1$'in bir alt kümesidir. Teoremi $\mathbf{L}[a]$ içinde uygularsak $\mathbf{L}[a]$ modelinin GCH'yi sağladığını görürüz. Bu modelin ilk sayılamaz ordinalini bizimkiyle karşılaştıralım.

$\mathbf{L}[a]$ içinde olan, $\omega$'dan bir ordinal üzerine örten bir fonksiyon, $\mathbf{V}$'de de bir fonksiyondur. Bu yüzden, @ex:cstr-cardinals örneğinde $\mathbf{L}$ için olduğu gibi, $\omega_1^{\mathbf{L}[a]} \le \omega_1$ olur. $a$ daha çok şey biliyorsa $\mathbf{L}[a]$ içinde daha çok fonksiyon vardır ve $\omega_1^{\mathbf{L}[a]}$ ordinali yalnızca büyüyebilir.

::: example ex:gchl-omega-one-la (Bir ordinali sayılabilir yapan bir gerçek sayı)
$\gamma$ sayılabilir sonsuz bir ordinal olsun. $\omega$'dan $\gamma$ üzerine birebir örten bir $f$ fonksiyonu seçelim ve $a$ şu küme olsun:
$$ a = \{2^m 3^n : f(m) < f(n)\} . $$
$\mathbf{L}[a]$ içinde, $\omega$ üzerindeki $\{(m, n) : 2^m 3^n \in a\}$ bağıntısını buluruz. Bu, tipi $\gamma$ olan bir iyi sıralamadır. Bir iyi sıralamanın tipi mutlaktır, bu yüzden $\mathbf{L}[a]$ bu sıralamadan $\gamma$'ya bir izomorfizma içerir. Böylece $\gamma$, $\mathbf{L}[a]$ içinde sayılabilirdir ve $\gamma < \omega_1^{\mathbf{L}[a]}$ olur.

Her sayılabilir ordinal için bu türden bir gerçek sayı vardır. Bütün sayılabilir ordinaller için aynı anda işe yarayan *bir* $a$ gerçek sayısı var mıdır? Varsa $\omega_1^{\mathbf{L}[a]} = \omega_1$ olur. $\mathbf{V} = \mathbf{L}$ altında her gerçek sayı işe yarar, örneğin $a = \emptyset$. Bir erişilemez kardinalle birlikte ZFC tutarlıysa, ZFC böyle bir gerçek sayının var olduğunu ispatlamaz.
:::

Bir gerçek sayının yerine $\omega_1$'in bir alt kümesi alınırsa bu her zaman mümkündür. Her sayılabilir $\gamma > 0$ için $\omega$'dan $\gamma$ üzerine örten bir $f_\gamma$ fonksiyonu seçelim. $A \subseteq \omega_1$ de bütün $(\gamma, n, f_\gamma(n))$ üçlülerini, $\omega_1^3$ ile $\omega_1$ arasında $\mathbf{L}$'de olan birebir örten bir fonksiyonla kodlasın. O zaman $\mathbf{L}[A]$, GCH'nin bir modelidir ve $\omega_1^{\mathbf{L}[A]} = \omega_1$ olur.

Hiçbir gerçek sayı işe yaramıyorsa şaşırtıcı bir sonuç çıkar: $\omega_1$, her $\mathbf{L}[a]$ içinde erişilemez bir kardinaldir. Bunu @exr:gchl-omega-one-inaccessible ispatlar ve ispat, $\mathbf{L}[a]$ içinde GCH'yi kullanır. Demek ki sayılabilir ordinaller ve gerçek sayılar hakkındaki bir önermenin gücü, en az bir erişilemez kardinalinki kadardır. Kısım 10.7 aynı durumu ölçülebilir bir kardinalin altında bulur, Kısım 11.6 ise $\mathbf{L}$'nin gerçek sayılarına yeniden bakar.

::: check chk:gchl-relative
1. $\kappa = \omega$ durumundaki ispat, $A$'nın $\omega_2$'nin değil de $\omega_1$'in bir alt kümesi olduğunu nerede kullanır?
2. Bir $a$ gerçek sayısı için @eq:gchl-pairs bağıntısını sadeleştirin. $\mathbf{L}[a]$ sınıfının hangi aşaması onun bütün gerçek sayılarını içerir?
3. $\omega_1^{\mathbf{L}[a]}$ her zaman $\mathbf{V}$'de bir kardinal midir?
4. $a$ ve $b$, $b \in \mathbf{L}[a]$ olan gerçek sayılar olsun. $\omega_1^{\mathbf{L}[a]}$ ile $\omega_1^{\mathbf{L}[b]}$ ordinallerini karşılaştırın.
:::
