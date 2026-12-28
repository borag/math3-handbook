---
title: Cisim üzerinde bir lif funktörü olmadan
source: content/F14-monoidal-categories/11-tannakian-categories/08-tnag-tannakian.md
source_hash: "95f2d29e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{H}$ kuaterniyonları, $\mathbb{R}$ üzerinde boyutu 4 olan bir bölme cebiridir. $\mathbb{R}$ üzerindeki bir kategorinin bir $X$ nesnesi için $\operatorname{End}(X) = \mathbb{H}$ olduğunu varsayalım. O zaman $\mathbb{H}$, gerçek uzaylara giden her $\mathbb{R}$-doğrusal $\omega$ funktörü için $\omega(X)$ üzerinde etki eder, dolayısıyla $\dim \omega(X)$, 4'ün bir katıdır. Kategori $X$'in boyutunun 2 olduğunu söylüyorsa ne olur?

## Bir gerçek kategori

$\mathcal{T}$ şu kategori olsun. Bir nesne, $J(V^n) \subseteq V^n$ ve
$$ J(v + w) = J(v) + J(w) , \qquad J(zv) = \bar{z} J(v) \quad (z \in \mathbb{C}) , \qquad J^2 = (-1)^n \text{, şurada: } V^n . $$ {#eq:tnag-real-structure}
koşullarını sağlayan bir $J \colon V \to V$ dönüşümüyle birlikte, sonlu boyutlu, $\mathbb{Z}$-dereceli bir $V = \bigoplus_n V^n$ karmaşık vektör uzayıdır. Bir morfizma, dereceleri koruyan ve $J$ ile değişmeli olan karmaşık doğrusal bir dönüşümdür. Tensör çarpımı, $J(v \otimes w) = J(v) \otimes J(w)$ ile, $\mathbb{C}$ üzerinde alınır ve simetri, işaretsiz takastır. Bu bir nesnedir, çünkü $V^m \otimes W^n$ üzerinde $J \otimes J$'nin karesi $(-1)^m (-1)^n = (-1)^{m + n}$'dir.

0 derecesinde böyle bir $J$ bir karmaşık eşlenik almadır: $V^0$, $\{ v : Jv = v \}$ gerçek uzayının karmaşıklaştırmasıdır. 1 derecesinde $Jv = zv$ olan, sıfırdan farklı hiçbir vektör yoktur, çünkü $J^2 v = \bar{z} z v$, $-v$ değildir. Demek ki 1 dereceli en küçük nesnenin karmaşık boyutu 2'dir (@fig:tnag-real). Bu nesne şudur:
$$ X = \mathbb{C}^2 , \qquad J(a, b) = (-\bar{b}, \bar{a}) . $$ {#eq:tnag-quaternion-object}

::: figure fig:tnag-real {fig=f14-tnag-real width=0.95}
İki derece üzerinde $J$ dönüşümü. Solda: 0 derecesinde $J$, karmaşık doğrunun bir yansımasıdır ve $J^2 = 1$'dir. Sağda: 1 derecesinde bir $v$ vektörü ve onun $Jv$, $-v$, $-Jv$ görüntüleri, uzunluğu 4 olan bir döngü oluşturur. $v$ ve $Jv$ vektörleri $\mathbb{C}$ üzerinde bağımsızdır.
:::

::: definition def:tnag-tannakian (Tannaka kategorisi)
$K$ bir cisim olsun. $K$ üzerinde bir **Tannaka kategorisi** (Tannakian category), @def:tnag-neutral içindeki birinci maddeyi sağlayan rijit bir simetrik monoidal yapısı olan, $K$-doğrusal bir $\mathcal{C}$ Abel kategorisidir. Bir $L \supseteq K$ cismi ve iki yandan tam, sadık, $K$-doğrusal, güçlü monoidal ve simetrik bir $\mathcal{C} \to \mathsf{Vect}_L$ funktörü, yani *$L$ üzerinde bir lif funktörü* var olmalıdır.
:::

Demek ki $L = K$ alabiliyorsak kategori nötrdür.

::: proposition prop:tnag-real (Nötr olmayan bir Tannaka kategorisi)
$\mathcal{T}$ kategorisi, $\mathbb{R}$ üzerinde bir Tannaka kategorisidir ve $\mathbb{C}$ üzerinde bir lif funktörü vardır. $\mathbb{R}$ üzerinde hiçbir lif funktörü yoktur.
:::

::: proof
*Adım 1: $\mathcal{T}$ bir Tannaka kategorisidir.* $J$ ile değişmeli olan karmaşık doğrusal dönüşümler bir gerçek vektör uzayı oluşturur, dolayısıyla $\mathcal{T}$, $\mathbb{R}$-doğrusaldır. Morfizmaların çekirdekleri ve görüntüleri derecelidir ve $J$ altında kararlıdır, dolayısıyla $\mathcal{T}$ bir Abel kategorisidir. Birim, $J(z) = \bar{z}$ ile, 0 derecesindeki $\mathbb{C}$'dir ve endomorfizmaları $\bar{z} = z$ olan $z$'ler, yani $\mathbb{R}$'dir. $V$'nin duali, $(V^*)^{-n} = (V^n)^*$ ve $(J \xi)(v) = \overline{\xi(J^{-1} v)}$ ile, $V^*$ karmaşık dual uzayıdır. Bu $J$ eşlenik doğrusaldır ve $(J^2 \xi)(v) = \xi(J^{-2} v) = (-1)^n \xi(v)$ olur. $(J \xi)(J v) = \overline{\xi(v)}$ olduğundan değerlendirme $J$ ile değişmelidir. $e_i$, $V$'nin bir tabanı ve $e^i$ dual taban ise $J e_i$ de bir tabandır ve dual tabanı $J e^i$'dir. Demek ki $\sum_i J e_i \otimes J e^i = \sum_i e_i \otimes e^i$ olur ve kodeğerlendirme $J$ ile değişmelidir. Derecelendirmeyi ve $J$'yi unutan $\mathcal{T} \to \mathsf{Vect}_{\mathbb{C}}$ funktörü iki yandan tam, sadık, $\mathbb{R}$-doğrusal, güçlü monoidal ve simetriktir.

*Adım 2: $X$'in endomorfizmaları.* $J$ ile değişmeli olan bir karmaşık matrisi $e_1$'in $(a, b)$ görüntüsü belirler, çünkü $e_2 = J e_1$, $J(a, b)$'ye gider. Demek ki
$$ \operatorname{End}(X) = \left\{ \begin{pmatrix} a & -\bar{b} \\ b & \bar{a} \end{pmatrix} : a, b \in \mathbb{C} \right\} = \mathbb{H} . $$ {#eq:tnag-quaternions}
Gerçekten böyle bir matris, $e_1$ ve $e_2$ üzerinde $J$ ile değişmelidir. Bu cebirin $\mathbb{R}$ üzerindeki boyutu 4'tür. İçindeki sıfırdan farklı bir matrisin determinantı $\lvert a \rvert^2 + \lvert b \rvert^2 \neq 0$'dır ve tersi yine bu biçimdedir. Demek ki bir bölme cebiridir.

*Adım 3: $X$'in boyutu.* $\dim X = \operatorname{ev}_X \circ \sigma_{X, X^*} \circ \operatorname{coev}_X \in \operatorname{End}(I)$ [[categorical-dimension|kategorik boyut]] olsun. @prop:rgpv-functor-dual gereğince güçlü monoidal bir funktör $\operatorname{ev}$ ve $\operatorname{coev}$'i bir değerlendirmeye ve bir kodeğerlendirmeye, simetrik bir funktör de $\sigma$'yı simetriye gönderir. Uzaylar için bu, alışılmış boyuttur. Demek ki $\mathbb{C}$ üzerindeki lif funktörü, $\operatorname{End}(I) = \mathbb{R}$ içinde $\dim X = 2$ verir.

*Adım 4: gerçek lif funktörü yoktur.* $\omega' \colon \mathcal{T} \to \mathsf{Vect}_{\mathbb{R}}$'nin bir lif funktörü olduğunu varsayalım. Adım 3 gereğince $\omega'(X)$ gerçek uzayının boyutu 2'dir. Funktör bir $\mathbb{H} \to \operatorname{End}(\omega'(X))$ gerçek cebir homomorfizması verir, dolayısıyla $\omega'(X)$, $\mathbb{H}$ bölme cebiri üzerinde bir vektör uzayıdır ve gerçek boyutu 4'ün bir katıdır. Bu bir çelişkidir.
:::

$X \otimes X$'in $e_1 \otimes e_2 - e_2 \otimes e_1$ vektörünü $J$ sabit bırakır. Bu vektör, derecesi 2 olan ve $J^2 = 1$ sağlayan bir doğruyu, $X$'in dış karesini gerer.

## Bütün lif funktörleri birlikte

$K$ üzerinde bir lif funktörü olmadığında bütün lif funktörleri aynı anda alınır: $K$ üzerindeki her $R \neq 0$ değişmeli cebiri için, sonlu üreteçli projektif $R$-modüllerine giden iki yandan tam, $K$-doğrusal, güçlü monoidal ve simetrik funktörler. Bunların herhangi ikisi, $R$'nin sadık düz bir genişlemesinden sonra izomorf olur. Böyle bir sisteme *afin gerbe* denir ve Tannaka kategorisi, onun temsillerinin kategorisidir. Bakınız: [@deligne1990] içindeki Teorem 1.12 ve [@delignemilne1982] içindeki Kısım 3.

## Ne zaman bir lif funktörü vardır?

$K$'nin karakteristiği 0 olsun ve $\mathcal{C}$, hiçbir funktör verilmeden, @def:tnag-neutral içindeki birinci maddedeki gibi olsun. Simetri, $S_n$'nin $X^{\otimes n}$ üzerinde bir etkisini verir. $\Lambda^n X$ *dış kuvveti*, şu çarpık simetrikleştiricinin görüntüsüdür:
$$ \frac{1}{n!} \sum_{w \in S_n} \operatorname{sgn}(w) \, w \colon X^{\otimes n} \to X^{\otimes n} . $$ {#eq:tnag-antisymmetrizer}
Bir $L$ cismi üzerindeki bir $\omega$ lif funktörü $\omega(\Lambda^n X) = \Lambda^n \omega(X)$ verir ve bu, $n > \dim \omega(X)$ için $0$'dır. Demek ki bir Tannaka kategorisinde her nesnenin bir dış kuvveti $0$'dır. Deligne karşıtını ispatladı ([@deligne1990] içindeki Teorem 7.1).

::: theorem thm:tnag-exterior (Deligne ölçütü)
$K$, karakteristiği 0 olan bir cisim olsun. $\mathcal{C}$, @def:tnag-neutral içindeki birinci maddeyi sağlayan rijit bir simetrik monoidal yapısı olan, $K$-doğrusal bir Abel kategorisi olsun. O zaman $\mathcal{C}$ ancak ve ancak her $X$ nesnesi için $\Lambda^n X = 0$ olan bir $n \geq 1$ varsa bir Tannaka kategorisidir.
:::

Bunu ispatsız ifade ediyoruz.

::: example ex:tnag-super-line (Paritesi tek olan bir doğru)
$\mathcal{C}$, $K$ üzerindeki sonlu boyutlu [[super-vector-space|süper vektör uzaylarının]] kategorisi, $L$ de paritesi tek olan doğru olsun. $L \otimes L$ üzerindeki simetri $-1$'dir. Demek ki $w \in S_n$, $L^{\otimes n}$ üzerinde $\operatorname{sgn}(w)$ ile etki eder, çarpık simetrikleştirici birim dönüşümdür ve bütün $n$ için $\Lambda^n L = L^{\otimes n} \neq 0$ olur. Bu kategori bir Tannaka kategorisi değildir. Bölüm 12 ona geri döner.
:::

::: check chk:tnag-tannakian
1. $V$, $\mathcal{T}$'nin bir nesnesi olsun. $n$ tek sayı olduğunda $V^n$'nin karmaşık boyutunun çift sayı olduğunu gösterin.
2. @eq:tnag-quaternion-object içindeki $X$ nesnesi için $\Lambda^3 X$ nedir?
3. @ex:tnag-super-line içindeki, paritesi tek olan $L$ doğrusunun kategorik boyutunu bulun. Kategorinin hiçbir lif funktörü olmadığının hangi ikinci ispatını elde edersiniz?
:::
