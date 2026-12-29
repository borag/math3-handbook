---
title: Tip atlama teoremi
source: content/F8-model-theory/08-omitting-types/03-omty-theorem.md
source_hash: "7d2e93a8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 8.2, tam bir teorinin her modelinin her yalıtılmış tipi gerçeklediğini gösterdi. Bu kısımdaki **tip atlama teoremi** (omitting types theorem), sayılabilir bir dilde bunun karşıtını ispatlar: hiçbir formülün yalıtmadığı bir tipi en az bir sayılabilir model atlar. İspat, F2'deki tamlık teoreminin ispatındaki gibi, modeli sabitlerden kurar ve her adımda tipin olası bir gerçeklenişini ortadan kaldırır.

## Teorem

::: theorem thm:omty-omitting-types (Tipleri atlamak)
$\mathcal{L}$ sayılabilir bir dil ve $T$, bir modeli olan bir $\mathcal{L}$-cümleleri kümesi olsun. Her $j \in \mathbb{N}$ için $\Sigma_j$, $T$'nin $n_j$ değişkenli ve $T$ üzerinde yalıtılmış olmayan bir kısmi tipi olsun. O zaman $T$'nin her $\Sigma_j$'yi atlayan sayılabilir bir modeli vardır.
:::

Model sonlu olabilir. Aile de sonlu olabilir: tiplerinden birini yineleyin. Aile boşsa ispatın $3k+2$ adımlarını atın.

::: proof
$C = \{c_0, c_1, c_2, \dots\}$ yeni sabit semboller ve $\mathcal{L}^+ = \mathcal{L} \cup C$ olsun. $\mathcal{L}^+$ dili sayılabilirdir, dolayısıyla cümlelerini $\sigma_0, \sigma_1, \sigma_2, \dots$ olarak listeleyebiliriz. $j \in \mathbb{N}$ ve $e$, $C$'nin sabitlerinden oluşan bir sıralı $n_j$-li olmak üzere, $(j, e)$ ikililerini de $(j_0, e_0), (j_1, e_1), \dots$ olarak listeleyebiliriz. Bir $e$ sıralısı bir sabiti birden çok kez içerebilir.

Her $s$ için $T \cup \Delta_s$'nin bir modeli olacak biçimde, $\mathcal{L}^+$-cümlelerinden oluşan sonlu $\Delta_0 \subseteq \Delta_1 \subseteq \Delta_2 \subseteq \cdots$ kümelerini kurarız. $\Delta_0 = \emptyset$ olsun. Her $k$ için üç adım vardır ve @fig:omty-witnesses bunları listeler.

*Adım $3k$, $\sigma_k$'ye karar verin.* $T \cup \Delta_{3k} \cup \{\sigma_k\}$'nin bir modeli varsa $\Delta_{3k+1} = \Delta_{3k} \cup \{\sigma_k\}$ olsun. Aksi hâlde $\Delta_{3k+1} = \Delta_{3k} \cup \{\neg \sigma_k\}$ olsun. İkinci durumda $T \cup \Delta_{3k}$'nin bir modeli $\neg \sigma_k$'yi sağlar, dolayısıyla $T \cup \Delta_{3k+1}$'in bir modeli vardır.

*Adım $3k+1$, bir tanık verin.* $\sigma_k \in \Delta_{3k+1}$ ise ve $\sigma_k$, $\exists y \, \psi(y)$ ise, $\Delta_{3k+1}$ içinde geçmeyen bir $c \in C$ seçin. Bu yapılabilir, çünkü $\Delta_{3k+1}$ sonludur. $\Delta_{3k+2} = \Delta_{3k+1} \cup \{\psi(c)\}$ olsun. @lem:mstr-new-constants lemmasının 2. maddesi gereğince $T \cup \Delta_{3k+1} \cup \{\psi(c)\}$'nin ancak ve ancak $T \cup \Delta_{3k+1} \cup \{\exists y \, \psi\}$'nin bir modeli varsa bir modeli vardır ve ikinci küme $T \cup \Delta_{3k+1}$'dir. Öbür durumda $\Delta_{3k+2} = \Delta_{3k+1}$ olsun.

*Adım $3k+2$, bir gerçeklenişi ortadan kaldırın.* $(j, e) = (j_k, e_k)$, $m = n_j$ ve $e = (e_1, \dots, e_m)$ olsun. Buradan sonra $e_i$, $e$'nin bir bileşenidir; $e_k$ yalnızca $(j_k, e_k)$ ikilisinde bütün bir sıralıdır. $\delta$, $\Delta_{3k+2}$'nin cümlelerinin tümel evetlemesi, bu küme boşsa $\forall z \, z = z$ cümlesi olsun. $\delta$'nın bağlı değişkenlerini, içinde hiçbir $x_l$ ve hiçbir $z_t$ geçmeyecek biçimde yeniden adlandırın. $d_1, \dots, d_r$, $C$'nin $\delta$'da geçen ve $e_1, \dots, e_m$ arasında olmayan sabitleri olsun. $\delta$'da her $d_t$'nin yerine yeni bir $z_t$ değişkeni, her $e_i$ sabitinin yerine de $e_l = e_i$ olan en küçük $l$ ile $x_l$ değişkenini koyun. Bu, bir $\delta'(x, z)$ $\mathcal{L}$-formülü verir. Şöyle olsun:
$$ \chi(x) = \exists z \, \delta'(x, z) \wedge \bigwedge_{e_i = e_l} x_i = x_l . $$
$T \cup \Delta_{3k+2}$'nin bir modelinde $(e_1, \dots, e_m)$ sıralısı $\chi$'yi sağlar, dolayısıyla $T \cup \{\exists x \, \chi\}$'nin bir modeli vardır. Varsayım gereğince $\chi$, $\Sigma_j$'yi $T$ üzerinde yalıtmaz. Demek ki $T \not\models \forall x \, (\chi \to \sigma)$ olan bir $\sigma \in \Sigma_j$ vardır. $\mathfrak{K}$, $T$'nin bir modeli ve $a \in K^m$, $\mathfrak{K} \models \chi(a) \wedge \neg \sigma(a)$ olsun, $b$ de $\mathfrak{K} \models \delta'(a, b)$ olan bir sıralı olsun. $e_i$'yi $a_i$ olarak yorumlayın; $e_i = e_l$ olduğunda $a_i = a_l$ olduğundan bu iyi tanımlıdır. $d_t$'yi $b_t$ olarak, $C$'nin öbür sabitlerini herhangi bir biçimde yorumlayın. Bu, $T \cup \Delta_{3k+2} \cup \{\neg \sigma(e)\}$'nin bir modelini verir. $\Delta_{3k+3} = \Delta_{3k+2} \cup \{\neg \sigma(e)\}$ olsun.

$\Delta^* = \bigcup_s \Delta_s$ olsun. $T \cup \Delta^*$'ın her sonlu alt kümesi bir $T \cup \Delta_s$'nin içindedir, dolayısıyla bir modeli vardır ve @thm:lsk-compactness gereğince $T \cup \Delta^*$'ın bir $\mathfrak{B}$ modeli vardır. Şimdi iki özellik gösteririz.

1. Her $\sigma$ $\mathcal{L}^+$-cümlesi için $\sigma$ ve $\neg \sigma$'dan tam olarak biri $\Delta^*$ içindedir. $\sigma = \sigma_k$ için $3k$ adımı gereğince en az biri oradadır. İkisi birden orada olsaydı ortak bir $\Delta_s$'nin içinde olurlardı ve $T \cup \Delta_s$'nin modeli olmazdı.
2. $\exists y \, \psi \in \Delta^*$ ise en az bir $c \in C$ için $\psi(c) \in \Delta^*$ olur. Gerçekten de $\exists y \, \psi$ bir $\sigma_k$'dir ve özellik 1 gereğince $3k$ adımı $\Delta_{3k+1}$'e $\sigma_k$'nin kendisini koymuştur. Sonra $3k+1$ adımı bir tanık eklemiştir.

Özellik 1 gereğince $\Delta^*$, $\mathfrak{B}$ içinde doğru olan $\mathcal{L}^+$-cümlelerinin kümesidir. Gerçekten de $\mathfrak{B} \models \sigma$ ve $\sigma \notin \Delta^*$ ise $\neg \sigma \in \Delta^*$ ve $\mathfrak{B} \models \neg \sigma$ olur.

$M = \{c^{\mathfrak{B}} : c \in C\}$ olsun. $f$, $\mathcal{L}$'nin bir fonksiyon sembolü ya da sabit sembolü ve $c'_1, \dots, c'_q \in C$ ise $\mathfrak{B} \models \exists y \, y = f(c'_1, \dots, c'_q)$ olur. Özellik 2 gereğince en az bir $c \in C$ için $c = f(c'_1, \dots, c'_q)$, $\Delta^*$ içindedir, dolayısıyla $f^{\mathfrak{B}}$, $M^q$'yu $M$ içine götürür. Demek ki $M$, $\mathfrak{B}$'nin bir $\mathfrak{M}^+$ alt yapısının evrenidir. Denklemin yerine bir $\psi(c'_1, \dots, c'_q, y)$ $\mathcal{L}^+$-formülü konunca aynı akıl yürütme @thm:lsk-tarski-vaught testinin koşulunu verir, dolayısıyla $\mathfrak{M}^+ \preccurlyeq \mathfrak{B}$ olur. $\mathfrak{M}$, $\mathfrak{M}^+$'nın $\mathcal{L}$'ye indirgemesi olsun. $T$, $\mathfrak{B}$ içinde doğru olduğundan $\mathfrak{M}$, $T$'nin bir modelidir ve $C$ sayılabilir olduğundan sayılabilirdir.

$a \in M^{n_j}$ olsun. $a_i = e_i^{\mathfrak{B}}$ olan $e_1, \dots, e_m \in C$ sabitlerini seçin. $(j, e)$ ikilisi bir $k$ için $(j_k, e_k)$'dir, dolayısıyla $3k+2$ adımı bir $\sigma \in \Sigma_j$ için $\neg \sigma(e)$'yi $\Delta^*$ içine koymuştur. O zaman $\mathfrak{B} \models \neg \sigma(e)$ ve $\mathfrak{M}^+ \preccurlyeq \mathfrak{B}$ olduğundan $\mathfrak{M} \models \neg \sigma(a)$ olur. Demek ki $a$, $\Sigma_j$'yi gerçeklemez ve $\mathfrak{M}$ her $\Sigma_j$'yi atlar.
:::

::: figure fig:omty-witnesses {fig=f8-omty-witnesses width=0.9}
İspatın görev listesi. Adımlar üçlü gruplar hâlinde gelir. $3k$ adımı $\sigma_k$ cümlesine karar verir, $3k+1$ adımı, $\sigma_k$ $\exists$ ile başlıyorsa ona bir tanık ekler ve $3k+2$ adımı $e_k$ sıralısının $\Sigma_{j_k}$'yi gerçeklememesini sağlar. Her adım en çok bir cümle ekler ve bir modelin varlığını korur.
:::

$\mathfrak{M}$'nin her elemanının $C$'de bir adı vardır, dolayısıyla her sıralının da, belki yinelemelerle, bir adı vardır. $3k+2$ adımının, yinelenen sabitleri olan sıralıları da ele almak zorunda olmasının nedeni budur. $\chi$'deki $x_i = x_l$ denklemleri, $\neg \sigma$'nın $a$ gerçeklenişinin yinelemelere uymasını sağlar.

@prop:omty-isolated-realized ile birlikte, sayılabilir bir dildeki tam bir teori için eksiksiz bir cevap elde ederiz. $T$'nin bir kısmi tipini, ancak ve ancak bu tip $T$ üzerinde yalıtılmış değilse en az bir sayılabilir model atlar. Sayılabilir bir dildeki bir $\mathfrak{M}$ yapısında, sayılabilir bir $A$ parametre kümesi üzerindeki bir $p$ tipi için de aynısı geçerlidir. Teoremi, sayılabilir $\mathcal{L}(A)$ dilindeki $\operatorname{Th}(\mathfrak{M}_A)$ tam teorisine uygulayın. Onun $p$'yi atlayan sayılabilir bir modeli, $A$'dan $K$ içine bir $a \mapsto a^{\mathfrak{K}}$ kısmi elemanter dönüşümü olan bir $\mathfrak{K} \equiv \mathfrak{M}$ yapısıdır ve $K$'nin hiçbir sıralısı $p$'nin görüntüsünü gerçeklemez.

::: example ex:omty-arithmetic-omit (Yeniden doğru aritmetik)
Kısım 8.1'deki $\Sigma = \{\bar{n} < x : n \in \mathbb{N}\}$ tipi, $T$ doğru aritmetiği üzerinde yalıtılmış değildir. Demek ki $T$'nin $\Sigma$'yı atlayan sayılabilir bir modeli vardır. $T$'nin $\Sigma$'yı atlayan her modelinin standart olmayan elemanı yoktur, dolayısıyla @prop:pa-standard-initial önermesinin 3. maddesi gereğince $\mathfrak{N}$'ye izomorftur. Burada teorem zaten bildiğimiz bir modeli verir.

Şimdi bir $c$ sabiti ekleyin ve $T' = T \cup \{\bar{n} < c : n \in \mathbb{N}\}$ olsun. $\{x < c\} \cup \{x \neq \bar{n} : n \in \mathbb{N}\}$ tipi, $x$'in $c$'nin altında standart olmayan bir eleman olduğunu söyler. $T'$'nün her modelinde $c - 1$ ile gerçeklenir, dolayısıyla teorem gereğince en az bir formül onu $T'$ üzerinde yalıtır. $S(x) = c$ formülü bunu yapar.
:::

## Sayılamaz diller

Dil hakkındaki varsayım atılamaz.

::: example ex:omty-uncountable (Sayılamaz bir dilde bir teori)
$\mathcal{L}$'nin, $\alpha < \omega_1$ için $c_\alpha$ ve $n \in \mathbb{N}$ için $d_n$ sabit sembolleri olsun; $T$, $c_\alpha$'ların ikişer ikişer farklı ve $d_n$'lerin ikişer ikişer farklı olduğunu söylesin. $\Sigma(x) = \{x \neq d_n : n \in \mathbb{N}\}$ olsun.

*Her model $\Sigma$'yı gerçekler.* $T$'nin bir modelinin en az $\aleph_1$ elemanı vardır: $c_\alpha$'ların değerleri. Bunların yalnızca sayılabilir çoklukta olanı $d_n$'lerin değerleridir, dolayısıyla en az bir eleman her $d_n$'den farklıdır. Özel olarak $\Sigma$, $T$'nin bir kısmi tipidir.

*Hiçbir formül $\Sigma$'yı yalıtmaz.* $\varphi(x)$ bir formül, $\mathfrak{K} \models T$ ve $b \in K$, $\mathfrak{K} \models \varphi(b)$ olsun. Bir $m$ için $b = d_m^{\mathfrak{K}}$ ise $T \not\models \forall x \, (\varphi \to x \neq d_m)$ olur. Aksi hâlde $d_N$, $\varphi$'de geçmeyecek biçimde bir $N$ seçin ve $\mathfrak{K}'$, $d_N$'nin $b$'ye taşındığı $\mathfrak{K}$ olsun. $d_n$'lerin $\mathfrak{K}'$ içindeki değerleri yine ikişer ikişer farklıdır, dolayısıyla $\mathfrak{K}' \models T$ olur. Ayrıca $\varphi$ $d_N$'den söz etmediğinden $\mathfrak{K}' \models \varphi(b)$ ve $\mathfrak{K}' \models b = d_N$ olur. Demek ki $T \not\models \forall x \, (\varphi \to x \neq d_N)$ olur.

Demek ki $T$'nin bir modeli vardır, $\Sigma$ yalıtılmış değildir ve $T$'nin hiçbir modeli $\Sigma$'yı atlamaz. $T$ teorisi tam değildir ve bu örnek için bu gereklidir. $T$'nin bir tamamlanışında her $d_n$ en çok bir $c_\alpha$'ya eşittir. Demek ki en az bir $c_\alpha$ her $d_n$'den farklıdır ve o zaman $x = c_\alpha$ formülü $\Sigma$'yı yalıtır. Ama tam teoriler de teoremi kurtarmaz. Kısım 8.2'deki kendinizi sınayın sorularının çözümü, sayılamaz bir dilde tam bir teori verir. Bu teorinin, yalıtılmış olmayan ve hiçbir modelin atlamadığı bir tipi vardır.
:::

Teoremin ispatı cümlelerin listesinde bozulur. Sayılamaz bir dilde kurmanın adımları sayılamaz bir listeyi baştan sona geçmek zorundadır ve bir limit adımında sonlu $\Delta_s$ kümesi sonsuz olur. O zaman $3k+2$ adımının akıl yürütmesi işlemez, çünkü $\Delta_s$'nin tümel evetlemesinin tek bir formül olmasını gerektirir.

::: check chk:omty-theorem

1. İspatta $\mathfrak{M}$'nin her elemanının neden $C$'de bir adı vardır?
2. $T$, boş dilde sonsuz bir kümenin teorisi olsun. $\{x_1 \neq x_2\}$ yalıtılmış mıdır? $\{x_1 \neq x_2, x_2 \neq x_3, x_1 \neq x_3\}$ yalıtılmış mıdır? Bunları hangi modeller atlar?
3. $T$, sayılabilir bir dilde tam olsun ve $\Sigma$, $T$'nin her sayılabilir modelinde gerçeklenen bir kısmi tipi olsun. $\Sigma$'nın yalıtılmış olduğunu gösterin.
:::
