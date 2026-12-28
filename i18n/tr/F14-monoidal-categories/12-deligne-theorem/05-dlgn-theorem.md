---
title: Deligne teoremi
source: content/F14-monoidal-categories/12-deligne-theorem/05-dlgn-theorem.md
source_hash: "9bfa4b3f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bölüm 11, vektör uzaylarına giden bir funktörden bir grup buldu. Funktör süper uzaylara gidiyorsa süper uzaylar dünyasında bir grup bekleriz. Bu nedir?

Bir afin grup şeması, bir değişmeli Hopf cebiridir (@thm:tnag-hopf). Bir Hopf cebiri, vektör uzayları kategorisinde bir Hopf monoididir ve Bölüm 4 her simetrik kategoride Hopf monoidlerini tanımlar. Demek ki kategoriyi değiştiririz. Bir *süper cebir*, simetrisiyle birlikte bütün süper uzayların kategorisinde bir monoid nesnesidir. Homojen $a$ ve $b$ için $ab = (-1)^{\lvert a \rvert \lvert b \rvert} ba$ ise değişmelidir (@eq:brcr-super-commutative).

::: definition def:dlgn-super-group (Afin süper grup şeması)
$K$, karakteristiği 2'den farklı bir cisim olsun. $K$ üzerinde bir $G$ **afin süper grup şeması** (affine super group scheme), $K$ üzerindeki süper uzayların simetrik kategorisinde bir $\mathcal{O}(G)$ değişmeli Hopf monoidiyle verilir. Bir $R$ değişmeli süper cebiri için $G(R)$ *noktaları*, @eq:tnag-group-law grup işlemiyle, $\mathcal{O}(G) \to R$ süper cebir homomorfizmalarıdır. $G$'nin bir *temsili*, dereceleri koruyan bir $V \to V \otimes \mathcal{O}(G)$ koetkisi olan sonlu boyutlu bir $V$ süper uzayıdır.

Bir süper uzayın *parite otomorfizması*, paritesi çift olan parça üzerinde $1$, paritesi tek olan parça üzerinde $-1$'dir. $\varepsilon \in G(K)$, $\varepsilon^2 = 1$ sağlasın ve $\varepsilon$ ile eşlenik alma, $\mathcal{O}(G)$'nin parite otomorfizması olsun. O zaman $\operatorname{Rep}_K(G, \varepsilon)$, $G$'nin, üzerlerinde $\varepsilon$'un parite otomorfizması olarak etki ettiği temsillerinin kategorisidir.
:::

Süper uzayların simetrisiyle $\operatorname{Rep}_K(G, \varepsilon)$, dualleri olan bir simetrik monoidal kategoridir.

::: example ex:dlgn-super-groups (Üç tür süper grup)
1. *Alışılmış gruplar.* $\mathcal{O}(G)$'nin paritesi çift olsun. Parite otomorfizması $1$'dir, dolayısıyla $\varepsilon$, mertebesi en çok 2 olan merkezî bir elemandır. $G$'nin bir temsili dereceyi $\varepsilon$'dan alır: paritesi çift olan parça $1$'in, paritesi tek olan parça $-1$'in özuzayıdır. Demek ki $\operatorname{Rep}_K(G, \varepsilon)$, yeni bir simetriyle $\operatorname{Rep}_K(G)$'dir; bu simetrinin, paritesi tek olan iki vektör arasında $-1$ işareti vardır. $\varepsilon = 1$ için hiçbir şey değişmez. $G = \mathbb{Z}/2$ ve $\varepsilon \neq 1$ için $\mathsf{sVect}_K$ elde ederiz.
2. *Sıfırın bir karekökü.* Paritesi tek olan ve $D^2 = 0$ sağlayan bir $D$ doğrusal dönüşümüyle birlikte $V$ süper uzaylarına bakın. $D$, $V \otimes W$ üzerinde $D(v \otimes w) = Dv \otimes w + (-1)^{\lvert v \rvert} v \otimes Dw$ ile etki etsin. Bu, $\xi$'nin paritesi tek ve $\xi^2 = 0$ olmak üzere $\mathcal{O}(G) = \Lambda(\xi) \otimes \mathcal{O}(\mathbb{Z}/2)$ olan süper grup için $\operatorname{Rep}_K(G, \varepsilon)$'dur.
3. *Dış cebirler.* $D_i D_j = - D_j D_i$ sağlayan bu türden $q$ tane $D_1, \dots, D_q$ dönüşümüyle her $q$ için bir süper grup elde ederiz.
:::

İkinci örnekte yalnızca iki basit nesne vardır: $K$ ve $L$. Ama paritesi çift olan bir $v$, paritesi tek olan bir $w$ ve $Dv = w$ olan uzay, basit nesnelerin bir toplamı değildir. Demek ki kategorinin sonlu sayıda basit nesnesi vardır ve kategori yarı basit değildir. Karakteristik 0'da alışılmış sonlu bir grup için bu, @thm:rphf-maschke gereğince olamaz.

## Teoremin ifadesi

@def:tnag-tensor-generator içindeki gibi, bir rijit simetrik kategorinin her nesnesi, $X^{\otimes m} \otimes (X^*)^{\otimes n}$ nesnelerinin sonlu bir direkt toplamının bir alt bölümüyse $X$'in kategorinin bir tensör üreteci olduğunu söyleriz.

::: theorem thm:dlgn-deligne (Deligne)
$K$, karakteristiği 0 olan cebirsel kapalı bir cisim olsun. $\mathcal{C}$, rijit bir simetrik monoidal yapısı olan, $K$-doğrusal bir Abel kategorisi olsun; öyle ki:

- nesnelerin izomorfizma sınıfları bir küme oluşturur, $\otimes$ funktörü morfizmalar üzerinde $K$-çift doğrusaldır ve $\operatorname{End}(I) = K$'dir;
- $\mathcal{C}$'nin bir [[tensor-generator|tensör üreteci]] vardır.

O zaman şunlar denktir.

1. $K$ üzerinde bir $G$ afin süper grup şeması ve @def:dlgn-super-group içindeki gibi bir $\varepsilon$ elemanı vardır; öyle ki $\mathcal{C}$, $K$-doğrusal bir simetrik monoidal kategori olarak $\operatorname{Rep}_K(G, \varepsilon)$'a denktir.
2. $\mathcal{C}$'nin her nesnesinin büyümesi ılımlıdır.
3. $\mathcal{C}$'nin her $X$ nesnesi için $S_\lambda(X) = 0$ olan bir $\lambda$ bölüntüsü vardır.
:::

Bu, burada ispatsız ifade edilmiştir [@deligne2002, Önerme 0.5 ve Teorem 0.6]. $\otimes$ funktörü @prop:rgpv-exact gereğince iki yandan tamdır ve koşul 2 ya da 3, morfizma uzaylarının sonlu boyutlu olduğunu verir, dolayısıyla bu ikisini istemeyiz. Deligne, teoremin bir tensör üreteci olmadan da doğru kaldığını yazar, ama ispatı bu durum içindir.

Gerektirmelerin ikisini biliyoruz. 1 geçerliyse, @def:dlgn-growth tanımından sonra gördüğümüz gibi, süper uzaylara giden unutkan funktör koşul 2'yi verir. 2 geçerliyse @prop:dlgn-growth-schur içindeki madde 2 gereğince 3 geçerlidir. Asıl iş 3'ten 1'e giden yoldur. Adımları şunlardır.

1. *Büyümeden Schur funktörlerine.* $X$'in tensör kuvvetleri yavaş büyüyorsa bir $S_\lambda$, $X$'i sıfırlar. Bu nesnelerin sınıfı toplamlar, tensör çarpımları, dualler, genişlemeler ve alt bölümler altında kapalıdır [@deligne2002, Önerme 0.5 ve Kısım 1].
2. *Büyük bir cebir üzerinde bir funktör.* Bir $R \neq 0$ değişmeli süper cebiri ve $\mathcal{C}$'den $R$ üzerindeki modüllere giden iki yandan tam, simetrik, güçlü monoidal bir funktör vardır. Her $X$'in görüntüsü, paritesi çift olan $p$ ve paritesi tek olan $q$ üreteci bulunan bir serbest modüldür [@deligne2002, Kısım 2].
3. *Cisim üzerinde bir funktör.* $R$ cebirinin yerine sonlu üreteçli bir cebir konabilir. $K$ cebirsel kapalı olduğundan bunun $K$'ye giden bir homomorfizması vardır ve $K$ üzerindeki süper uzaylara giden bir funktör elde ederiz [@deligne2002, Kısım 3 ve 4].
4. *Geri kurma.* Funktör, @thm:tnag-deligne-milne içindekiyle aynı biçimde, $G$'yi verir [@deligne1990, Kısım 8].

Bir Schur funktörünün sıfır olması adım 2'de işe girer: @fig:dlgn-hook-shape içindeki gibi $p$ ve $q$'yu sınırlar. Karakteristik 0 varsayımı baştan beri kullanılır, çünkü $S_\lambda$'lar $e_\lambda$ idempotentlerini gerektirir.

## Yarı basit kategoriler

$K$ üzerinde bir *simetrik füzyon kategorisi*, bir simetrisi olan ve izomorfizma farkıyla sonlu sayıda basit nesnesi bulunan, $K$ üzerinde yarı basit bir tensör kategorisidir (@def:rgpv-tensor-category).

::: corollary cor:dlgn-fusion (Simetrik füzyon kategorileri)
$K$, karakteristiği 0 olan cebirsel kapalı bir cisim olsun. $K$ üzerindeki her simetrik füzyon kategorisi, $K$-doğrusal bir simetrik monoidal kategori olarak, sonlu bir $G$ grubu ve $\varepsilon^2 = 1$ olan merkezî bir $\varepsilon$ elemanı için $\operatorname{Rep}_K(G, \varepsilon)$'a denktir.
:::

Bunu ispatsız ifade ediyoruz [@deligne2002, Sonuç 0.8]; ayrıca bakınız: [@etingof2015, Kısım 9.9]. Bir bölümü kolaydır: böyle bir kategorinin büyümesi ılımlıdır. $X_1, \dots, X_r$ basit nesneler, $N$ de $X \otimes X_i$'lerin uzunluklarının en büyüğü olsun. O zaman $n$ üzerinde tümevarımla $X^{\otimes n}$'nin uzunluğu en çok $N^n$'dir.

Demek ki karakteristiği 0 olan cebirsel kapalı bir cisim üzerinde, simetrisi olan bir füzyon kategorisi, bir $\varepsilon$ seçilmiş sonlu bir gruptan gelir. Bir simetri olmadan bu, doğru olmaktan çok uzaktır (F25 cildi). Yarı basitlik olmadan da, @ex:dlgn-super-groups içindeki ikinci madde gereğince, yanlıştır.

::: check chk:dlgn-theorem
1. Aşikâr grup için $\operatorname{Rep}_K(G, \varepsilon)$ hangi kategoridir? Mertebesi 2 olan elemanıyla $G = \mathbb{Z}/4$ için dört doğrunun hangilerinin paritesi tektir?
2. @ex:dlgn-super-groups içinde, $V \otimes W$ üzerinde $D^2 = 0$ olduğunu kontrol edin. İşarete nerede ihtiyacınız var?
3. $\mathbb{Z}$'nin sonlu boyutlu uzaylar üzerindeki bütün temsillerinin kategorisi, @thm:dlgn-deligne koşullarının hangilerini sağlar?
:::
