---
title: Sabit cisimler
source: content/A5-galois-theory/06-galois-fundamental-theorem/02-ftgt-fixed.md
source_hash: "18d8e52c"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Galois grubu cisimlerden gruplara gider: $K$ ile $L$ arasındaki bir $E$ cismi, onu sabit bırakan otomorfizmalardan oluşan $\operatorname{Gal}(L/E)$ grubunu verir. Bu kısım diğer yöndeki dönüşümü kurar: otomorfizmalardan oluşan bir gruptan, onun sabit bıraktığı elemanların cismine gideriz. Sonra bu cismin büyüklüğünü ölçeriz.

## Sabit elemanların cismi

::: definition def:ftgt-fixed-field (Sabit cisim)
$L$ bir cisim ve $H$, $L$'nin otomorfizmalarından oluşan bir küme olsun. $H$'ye ait **sabit cisim** (fixed field) şudur:
$$ L^H = \{ a \in L : h(a) = a \text{ şu elemanların her biri için: } h \in H \} . $$
:::

::: lean def:ftgt-fixed-field
:::

$L^H$, $L$'nin bir alt cismidir. 0 ve 1'i içerir. $h(a) = a$ ve $h(b) = b$ ise $h(a - b) = a - b$, $h(ab) = ab$ olur ve $a \neq 0$ için $h(a^{-1}) = a^{-1}$ olur. $H \subseteq \operatorname{Gal}(L/K)$ ise $K \subseteq L^H$ olur. Böylece $L^H$, $L/K$ genişlemesinin bir ara cismidir. Bir kümenin sabit cismi, o kümenin ürettiği alt grubun sabit cismidir. Bu yüzden $H$'nin bir alt grup olduğunu varsayabiliriz.

Elemanları sabit bırakmak, bir grup etkisinin sabit noktalarıyla aynı fikirdir (A3, @def:act-fixed-points). $H$ grubu $L$ kümesine etki eder ve $L^H$, $H$'nin tamamının sabit bıraktığı noktaların kümesidir. Yeni olan, sabit noktalar kümesinin bir cisim olmasıdır.

Şimdi $G = \operatorname{Gal}(L/K)$ grubunun $H$ alt grupları ile $L/K$ genişlemesinin $E$ ara cisimleri arasında iki dönüşümümüz var:
$$ H \longmapsto L^H, \qquad E \longmapsto \operatorname{Gal}(L/E) . $$
İkisi de kapsamayı tersine çevirir: daha büyük bir grup daha az elemanı sabit bırakır ve daha büyük bir cisim daha az otomorfizma tarafından sabit bırakılır. Gidip gelince şunu elde ederiz:
$$ H \subseteq \operatorname{Gal}(L/L^H), \qquad E \subseteq L^{\operatorname{Gal}(L/E)} , $$
çünkü her $h \in H$, $L^H$'yi sabit bırakır ve $E$'nin her elemanı $\operatorname{Gal}(L/E)$ tarafından sabit bırakılır. Temel teorem, $L/K$ Galois olduğunda iki kapsamanın da eşitlik olduğunu söyler. Birincisi aşağıdaki Artin teoremidir. İkincisi için genişlemenin normal ve ayrılabilir olması gerekir ve @sec:ftgt-galois bunu ispatlar.

## İlk iki örnek

::: example ex:ftgt-fixed-sqrt (Q(√2, √3) içindeki sabit cisimler)
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ olsun ve @ex:ftgt-four-groups örneğindeki gibi $\sigma \colon \sqrt 2 \mapsto -\sqrt 2$ ve $\tau \colon \sqrt 3 \mapsto -\sqrt 3$ alalım. $L$'nin her elemanı $c_i \in \mathbb{Q}$ için $a = c_0 + c_1\sqrt 2 + c_2\sqrt 3 + c_3\sqrt 6$ biçimindedir ve
$$ \sigma(a) = c_0 - c_1\sqrt 2 + c_2\sqrt 3 - c_3\sqrt 6 . $$
Böylece ancak ve ancak $c_1 = c_3 = 0$ ise $\sigma(a) = a$ olur ve $L^{\langle\sigma\rangle} = \mathbb{Q}(\sqrt 3)$ bulunur. Aynı biçimde $L^{\langle\tau\rangle} = \mathbb{Q}(\sqrt 2)$ ve $L^{\langle\sigma\tau\rangle} = \mathbb{Q}(\sqrt 6)$ olur. Grubun tamamı yalnızca $c_0$'ı sabit bırakır, bu yüzden $L^{V_4} = \mathbb{Q}$ olur.
:::

Daha büyük bir cisimde koordinatları yazmak daha zordur. Bir alt grubun sabit bıraktığı bir eleman, koordinatlar olmadan, bir yörüngeyi toplayarak kurulabilir.

::: example ex:ftgt-period (Q(ζ₇) içinde bir yörünge üzerinden toplam)
$\zeta = e^{2\pi i/7}$ ve $H = \langle\sigma_2\rangle$ olsun. Burada @ex:ftgt-zeta7 örneğindeki gibi $\sigma_2(\zeta) = \zeta^2$ alınır. 2'nin 7 modülündeki kuvvetleri $2, 4, 1$'dir. Bu yüzden $H = \{1, \sigma_2, \sigma_4\}$ grubunun mertebesi 3'tür. Bu grup $\zeta \mapsto \zeta^2 \mapsto \zeta^4 \mapsto \zeta$ biçiminde hareket ettirir (@fig:ftgt-fixed-field). Şu toplam
$$ \eta = \zeta + \zeta^2 + \zeta^4 $$
$\sigma_2$ tarafından sabit bırakılır, çünkü $\sigma_2$ üç terimini kendi aralarında permüte eder. Yani $\eta \in L^H$ olur. Diğer üç kök $\eta' = \zeta^3 + \zeta^5 + \zeta^6$ değerini verir. O zaman $\eta + \eta' = -1$ olur, bu da altı aşikâr olmayan kökün toplamıdır. Çarpımı açarsak $\eta\eta' = 3 + (\zeta + \dots + \zeta^6) = 2$ bulunur. Böylece $\eta$ ve $\eta'$, $x^2 + x + 2$ polinomunun kökleridir ve
$$ \eta = \frac{-1 + \sqrt{-7}}{2} . $$
Yani $\mathbb{Q}(\sqrt{-7}) \subseteq L^H$ olur. Gauss, $\eta$ gibi toplamlara periyot adını verdi.
:::

::: figure fig:ftgt-fixed-field {fig=a5-ftgt-fixed-field width=0.55}
Birim çember üzerindeki yedinci birim kökler. $\sigma_2 \colon \zeta \mapsto \zeta^2$ otomorfizması $\zeta \to \zeta^2 \to \zeta^4 \to \zeta$ biçiminde hareket ettirir (oklar). Bu yörüngenin toplamı olan $\eta$, $\sigma_2$ tarafından sabit bırakılır. $\eta$, $(-1 + i\sqrt 7)/2$ noktasıdır ve diğer üç kökün toplamı olan $\eta'$ onun karmaşık eşleniğidir.
:::

$L^H$, $\mathbb{Q}(\sqrt{-7})$'den daha büyük müdür? $\mathbb{Q}$ üzerindeki derecesi henüz bilinmiyor. Artin teoremi bunu verir: $[L : L^H] = \lvert H\rvert = 3$, dolayısıyla $[L^H : \mathbb{Q}] = 2$ ve $L^H = \mathbb{Q}(\sqrt{-7})$ olur.

## Dedekind teoremi

Artin teoreminin ispatı $L$ üzerinde doğrusal cebir kullanır ve bir gruptan bir cisme giden dönüşümlerle ilgili bir önermeyle başlar.

::: definition def:ftgt-character (Karakter)
$G$ bir grup ve $L$ bir cisim olsun. $L$'nin çarpımsal grubuna giden bir $\chi \colon G \to L^\times$ grup homomorfizmasına $G$'nin $L$ içindeki bir karakteri, kısaca bir **grubun karakteri** (character of a group) denir.
:::

::: lean def:ftgt-character
:::

Her $\sigma \colon L \to M$ cisim homomorfizması, bir $L^\times \to M^\times$ karakterine kısıtlanır, çünkü $\sigma(ab) = \sigma(a)\sigma(b)$ ve $a \neq 0$ için $\sigma(a) \neq 0$ olur. Değerleri $L$ içinde olan karakterler, $G \to L$ fonksiyonları olarak toplanabilir ve $L$'nin elemanlarıyla çarpılabilir. Karakterler arasındaki bir bağıntı, $c_i \in L$ olmak üzere $c_1\chi_1 + \dots + c_n\chi_n = 0$ denklemidir. Bu, her $g \in G$ için $\sum c_i\chi_i(g) = 0$ demektir. Sıradaki teorem, yani **karakterlerin bağımsızlığı** (independence of characters), aşikâr bağıntıdan başka bağıntı olmadığını söyler.

::: theorem thm:ftgt-dedekind (Karakterlerin bağımsızlığı için Dedekind teoremi)
$\chi_1, \dots, \chi_n$, bir $G$ grubunun bir $L$ cismine giden, birbirinden farklı karakterleri olsun. $c_1, \dots, c_n \in L$ ve
$$ c_1\chi_1(g) + \dots + c_n\chi_n(g) = 0 \quad \text{şu elemanların her biri için: } g \in G , $$
ise $c_1 = \dots = c_n = 0$ olur.
:::

::: proof
Teoremin yanlış olduğunu varsayalım ve sıfırdan farklı katsayısı en az olan bir bağıntı seçelim. Katsayısı 0 olan karakterleri atın ve yeniden numaralandırın, böylece $c_1, \dots, c_m$ hepsi sıfırdan farklı olsun. O zaman $m \geq 2$ olur, çünkü $c_1\chi_1(g) = 0$ eşitliği $\chi_1(g) \neq 0$ olduğundan $c_1 = 0$ olmasını gerektirir.

$\chi_1 \neq \chi_m$ olduğundan, $\chi_1(h) \neq \chi_m(h)$ olan bir $h \in G$ vardır. Bağıntıyı $hg$ üzerine uygulayın ve $\chi_i(hg) = \chi_i(h)\chi_i(g)$ eşitliğini kullanın:
$$ \sum_{i=1}^m c_i\chi_i(h)\chi_i(g) = 0 \quad \text{şu elemanların her biri için: } g . $$
İlk bağıntıyı $\chi_m(h)$ ile çarpın ve çıkarın:
$$ \sum_{i=1}^{m-1} c_i\bigl(\chi_i(h) - \chi_m(h)\bigr)\chi_i(g) = 0 \quad \text{şu elemanların her biri için: } g . $$
$i = m$ terimi düştü ve $\chi_1$'in katsayısı $c_1(\chi_1(h) - \chi_m(h)) \neq 0$ olur. Bu, sıfırdan farklı katsayısı $m$'den az olan aşikâr olmayan bir bağıntıdır ve bu bir çelişkidir.
:::

::: lean thm:ftgt-dedekind
:::

Otomorfizmalar için teorem şunu söyler. $\sigma_1, \dots, \sigma_n$, $L$'nin farklı otomorfizmaları ise ve her $a \in L$ için $\sum c_i\sigma_i(a) = 0$ ise, her $c_i$ sıfırdır. Teoremi $G = L^\times$ ile uygulayın. $a = 0$ durumu bir şey eklemez.

::: example ex:ftgt-dedekind-matrix (Bir taban üzerinde dört otomorfizma)
$L = \mathbb{Q}(\sqrt 2, \sqrt 3)$ için $1, \sigma, \tau, \sigma\tau$ dört otomorfizmasını $1, \sqrt 2, \sqrt 3, \sqrt 6$ tabanına göre yazın. $\chi(w)$ değerlerinin matrisinin satırları şunlardır:
$$ (1, \sqrt 2, \sqrt 3, \sqrt 6), \quad (1, -\sqrt 2, \sqrt 3, -\sqrt 6), \quad (1, \sqrt 2, -\sqrt 3, -\sqrt 6), \quad (1, -\sqrt 2, -\sqrt 3, \sqrt 6) . $$
Son üç sütundan $\sqrt 2$, $\sqrt 3$ ve $\sqrt 6$ çarpanlarını dışarı alın. Geriye işaretlerden oluşan bir matris kalır. Dört satırı ortogonaldir, her birinin uzunluğu 2'dir ve determinantı 16'dır. Böylece değerler matrisinin determinantı $16\sqrt 2\sqrt 3\sqrt 6 = 96 \neq 0$ olur. $c \neq 0$ olan bir $\sum c_i\sigma_i = 0$ bağıntısı satırları doğrusal bağımlı yapardı. Yani burada Dedekind teoremi, bir matrisin tersinir olduğu önermesidir.
:::

## Artin teoremi

::: theorem thm:ftgt-artin (Artin teoremi)
$H$, bir $L$ cisminin otomorfizmalarından oluşan sonlu bir grup ve $F = L^H$ olsun. O zaman

1. $[L : F] = \lvert H\rvert$;
2. $\operatorname{Gal}(L/F) = H$.
:::

::: proof
$H = \{\sigma_1, \dots, \sigma_n\}$ olsun ve $\sigma_1 = 1$ alalım.

Önce $[L : F] \geq n$ olduğunu gösterelim. $L$'nin $F$ üzerinde $m < n$ olan bir $w_1, \dots, w_m$ tabanı olduğunu varsayalım. $n$ tane $x_i$ bilinmeyeni içeren şu $m$ doğrusal denklem
$$ \sum_{i=1}^n \sigma_i(w_j)\,x_i = 0, \qquad j = 1, \dots, m , $$
$x \neq 0$ olan bir $x \in L^n$ çözümüne sahiptir. Her $a \in L$, $b_j \in F$ için $a = \sum_j b_jw_j$ biçimindedir ve $\sigma_i(b_j) = b_j$ olur. Böylece
$$ \sum_i x_i\sigma_i(a) = \sum_j b_j \sum_i x_i\sigma_i(w_j) = 0 $$
eşitliği her $a \in L$ için geçerlidir. Bu, $\sigma_i$'ler arasında aşikâr olmayan bir bağıntıdır ve @thm:ftgt-dedekind bunu dışlar.

Sonra $[L : F] \leq n$ olduğunu gösterelim. $w_1, \dots, w_{n+1} \in L$ alalım. Bunların $F$ üzerinde doğrusal bağımlı olduğunu göstereceğiz. $n + 1$ bilinmeyenli şu $n$ denklem
$$ \sum_{j=1}^{n+1} \sigma_i(w_j)\,x_j = 0, \qquad i = 1, \dots, n , $$
$L^{n+1}$ içinde $x \neq 0$ olan bir çözüme sahiptir (@fig:ftgt-artin). Sıfırdan farklı bileşeni en az olan bir çözüm seçin. $x_1 \neq 0$ olacak biçimde yeniden numaralandırın ve $x_1$'e bölün, böylece $x_1 = 1$ olsun.

$\tau \in H$ olsun. $i$ satırının denklemine $\tau$ uygulandığında $\sum_j \tau\sigma_i(w_j)\tau(x_j) = 0$ elde edilir. $i$, $1, \dots, n$ üzerinde dolaşırken $\tau\sigma_i$ çarpımları $H$'nin bütün elemanlarını birer kez dolaşır. Böylece $\tau(x) = (\tau(x_1), \dots, \tau(x_{n+1}))$ de bir çözümdür ve $x - \tau(x)$ de öyledir. Bunun ilk bileşeni $1 - \tau(1) = 0$'dır ve $x$'in 0 olduğu her yerde 0'dır. Yani sıfırdan farklı bileşenleri $x$'inkinden azdır ve $x$'in seçimi gereğince sıfırdır. Böylece her $j$ ve her $\tau \in H$ için $\tau(x_j) = x_j$ olur, yani $x_j \in F$ olur.

Şimdi $\sigma_1 = 1$ olan satıra bakın: $\sum_j w_jx_j = 0$, burada $x_j \in F$ ve $x_1 = 1$. Yani $w_1, \dots, w_{n+1}$, $F$ üzerinde bağımlıdır. Dolayısıyla $[L : F] \le n$ olur ve madde 1 ispatlanmıştır.

Madde 2 için, $H$'nin her elemanı $F$'yi sabit bırakır, bu yüzden $H \subseteq \operatorname{Gal}(L/F)$ olur. @prop:sepn-aut-equality gereğince $\lvert\operatorname{Gal}(L/F)\rvert \le [L : F] = n = \lvert H\rvert$ olur. Böylece iki grup eşittir.
:::

::: lean thm:ftgt-artin
:::

::: figure fig:ftgt-artin {fig=a5-ftgt-artin width=0.8}
İspatın ikinci yarısındaki doğrusal sistem, $n = 3$ için. $i$ satırı $\sigma_i(w_1), \dots, \sigma_i(w_4)$ değerlerini içerir. Dört bilinmeyenli üç denklemin her zaman $x \neq 0$ olan bir çözümü vardır ve bu tür çözümlerin en kısasının bileşenleri sabit cisimde çıkar.
:::

Teorem bir taban cismine ihtiyaç duymaz: herhangi bir cismin otomorfizmalarından oluşan herhangi bir sonlu grup yeter. Taban cismi, gruptan $L^H$ olarak çıkar. Bu, Bölüm 2'nin tersidir; orada $K$ ve $f$ ile başlayıp grubu bulmuştuk.

::: example ex:ftgt-fixed-kappa (Bir transpozisyonun sabit cismi)
$\theta = \sqrt[3]{2}$ olmak üzere $L = \mathbb{Q}(\theta, \omega)$ içinde karmaşık eşlenik alma $\kappa$, $\theta$'yı sabit bırakır, bu yüzden $\mathbb{Q}(\theta) \subseteq L^{\langle\kappa\rangle}$ olur. @thm:ftgt-artin gereğince $[L : L^{\langle\kappa\rangle}] = 2$ olur, dolayısıyla $[L^{\langle\kappa\rangle} : \mathbb{Q}] = 3 = [\mathbb{Q}(\theta) : \mathbb{Q}]$ olur. Demek ki $L^{\langle\kappa\rangle} = \mathbb{Q}(\theta)$ olur. Aynı sayım @ex:ftgt-period örneğini de bitirir: $L^{\langle\sigma_2\rangle} = \mathbb{Q}(\sqrt{-7})$.
:::

Örnekteki yöntem kullanılacak yöntemdir. $H$'nin sabit bıraktığı bazı elemanları bulun, bunların ürettiği cismin derecesini hesaplayın ve $[L : K]/\lvert H\rvert$ ile karşılaştırın. Dereceler uyuşuyorsa sabit cisim bulunmuştur.

::: check chk:ftgt-fixed
1. $\mathbb{Q}(\sqrt 2, \sqrt 3)$ içinde $\sigma\tau$'nun sabit cismini, @ex:ftgt-fixed-sqrt örneğindeki gibi doğrudan koordinatlardan bulun.
2. $\zeta = e^{2\pi i/7}$ olmak üzere $\operatorname{Gal}(\mathbb{Q}(\zeta)/\mathbb{Q})$ içinde $H = \{1, \sigma_6\}$ olsun. $\zeta + \sigma_6(\zeta)$ hangi gerçek sayıdır? $[L^H : \mathbb{Q}]$ kaçtır?
3. $\chi_1, \chi_2 \colon \mathbb{Z} \to \mathbb{C}^\times$ dönüşümleri $\chi_1(k) = 2^k$ ve $\chi_2(k) = 3^k$ olsun. Her $k$ için $c_12^k + c_23^k = 0$ olmasının $c_1 = c_2 = 0$ sonucunu verdiğini doğrudan gösterin.
:::
