---
title: "Başka teoremler"
source: content/N15-several-complex-variables/10-stein-manifolds/09-stei-further.md
source_hash: "ff63be03"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Stein manifoldları hakkında dört teoremi ispatsız ifade ediyoruz. Birincisi, bağlantılı olanların bir $\mathbb{C}^N$'nin altmanifoldları olduğunu söyler. İkincisi onları gerçek bir fonksiyonla bulur. Üçüncüsü bütün açık Riemann yüzeylerini kapsar, dördüncüsü ise holomorf problemleri sürekli olanlarla karşılaştırır.

::: theorem thm:stei-embedding (Gömme) {lean="none: stated without proof, Mathlib has no Stein manifolds"}
$X$, $n \ge 1$ boyutlu bağlantılı bir Stein manifoldu olsun. O zaman $X$, $\mathbb{C}^{2n + 1}$'in kapalı bir altmanifolduna biholomorftur. $n \ge 2$ için, $N = \lfloor 3n/2 \rfloor + 1$ olmak üzere, $\mathbb{C}^N$'nin kapalı bir altmanifolduna biholomorftur.
:::

@prop:stei-polyhedra önermesinde $X$'in parçalarını kutulara gömdük. Bishop ve Narasimhan bütün $X$ için bir dönüşüm buldu [@bishop1961; @narasimhan1960]. İkinci ifadeyi Eliashberg ile Gromov [@eliashberggromov1992] ve Schürmann ispatladı. Her $n \ge 2$ için daha küçük bir $N$'nin mümkün olmadığı örnekler vardır. $n = 1$ için teorem $\mathbb{C}^3$'ü verir. Her açık Riemann yüzeyinin $\mathbb{C}^2$'nin kapalı bir altmanifoldu olup olmadığını bilmiyoruz. Bu sonuçları [@forstnericlarusson2011, Kısım 2] derlemesi listeler.

## Gerçek fonksiyonlar

Pürüzsüz bir $\varphi : X \to \mathbb{R}$ fonksiyonu, her haritada öyleyse, yani Levi formu her noktada pozitif tanımlıysa kesin çoklu alt harmoniktir. Zincir kuralı gereğince bu, haritaya bağlı değildir. Bütün $\{\varphi \le c\}$ kümeleri kompaktsa bir tüketme fonksiyonudur.

::: theorem thm:stei-grauert (Grauert) {lean="none: stated without proof, Mathlib has no Stein manifolds"}
Bir karmaşık manifold ancak ve ancak pürüzsüz, kesin çoklu alt harmonik bir tüketme fonksiyonu varsa bir Stein manifoldudur.
:::

$\mathbb{C}^n$'deki açık kümeler için bu, @thm:plsh-exhaustion ile birlikte, @sec:lvpb-theorem kısmındaki Levi probleminin çözümüdür. Grauert onu manifoldlar için ispatladı [@grauert1958]. Bağlantılı $X$ için bir yön @thm:stei-embedding teoreminden çıkar: $\mathbb{C}^N$'nin kapalı bir altmanifoldu üzerinde $|z|^2$ fonksiyonu böyle bir tüketme fonksiyonudur. Bir haritada $\frac{i}{2}\partial\bar\partial\varphi$, Levi formunun matrisiyle @eq:stei-kahler formudur. Demek ki her Stein manifoldunun bir Kähler formu vardır.

Morse teorisinin yöntemleriyle $\varphi$ fonksiyonu, $n$ boyutlu bir Stein manifoldunun, boyutu en çok $n$ olan bir CW kompleksinin homotopi tipinde olduğunu da gösterir [@forstnericlarusson2011, Kısım 2]. Bu, @cor:stei-topology sonucundan güçlüdür.

::: theorem thm:stei-surfaces (Behnke ve Stein) {lean="none: stated without proof, Mathlib has no Stein manifolds"}
Kompakt olmayan, $1$ boyutlu her bağlantılı karmaşık manifold bir Stein manifoldudur.
:::

Bu, Stein manifoldunun tanımından önce ispatlandı [@behnkestein1949]. $2$ boyutta, örneğin $\mathbb{C}^2 \setminus \{0\}$ için, bu doğru değildir.

## Oka ilkesi

@thm:stei-picard gereğince bir Stein manifoldu üzerindeki doğru demetlerinin holomorf ve sürekli anlamdaki sınıflandırmaları aynıdır. $r$ ranklı bir *vektör demeti*, $U_j \times \mathbb{C}^r$ çarpımlarından, $U_j \cap U_k$ üzerinde $g_{jk}g_{k\ell} = g_{j\ell}$'yi sağlayan tersinir $g_{jk}$ matrisleriyle yapıştırılır. $g_{jk}$'ler holomorfsa holomorf bir vektör demeti, sürekliyse sürekli bir vektör demetidir. $r \ge 2$ için matrisler değişmeli değildir. Demek ki $H^1$ bir grup değildir ve üstel dizi yoktur.

::: theorem thm:stei-bundles (Grauert, vektör demetleri) {lean="none: stated without proof, Mathlib has no Stein manifolds"}
$X$ bir Stein manifoldu olsun.

1. $X$ üzerindeki her sürekli karmaşık vektör demeti, sürekli demet olarak, holomorf bir vektör demetine izomorftur.
2. $X$ üzerinde, sürekli demet olarak izomorf olan iki holomorf vektör demeti, holomorf demet olarak da izomorftur.
:::

Teorem [@grauert1958b] makalesindendir. Cartan lemması, onun iki kutu için olan durumudur. $K' \cap K''$ üzerindeki bir $M$ matrisiyle verilen bir vektör demeti aşikârdır ve $M = c'c''$, onun holomorf anlamda aşikâr olduğunu söyler.

İki vektör demetinin bir izomorfizması, lifleri tersinir matrisler grubunun kopyaları olan üçüncü bir demetin bir kesitidir. Demek ki 2. madde, sürekli bir kesitin yerine holomorf bir kesit konabileceğini söyler. **Oka ilkesi** (Oka principle) bu ifadenin genel biçimidir: *bir Stein manifoldu üzerinde, sürekli fonksiyonlarla çözümü olan bir problemin holomorf fonksiyonlarla da çözümü vardır*. Teorem bulmak için bir kuraldır ve her durum bir ispat gerektirir.

Deformasyonu da içeren çağdaş biçimi @fig:stei-oka içinde görüyorsunuz. Hangi liflere izin verilir? $Y$ bir karmaşık manifold, $K \subseteq \mathbb{C}^m$ de kompakt ve dışbükey olsun. $g$, $K$'nin bir komşuluğundan $Y$'ye holomorf bir dönüşüm olsun. Bütün $m$ ve $K$'ler için böyle her $g$, $K$ üzerinde holomorf $\mathbb{C}^m \to Y$ dönüşümlerinin düzgün limitiyse $Y$'ye *Oka manifoldu* deriz. O zaman bir Stein manifoldundan $Y$'ye giden her sürekli dönüşüm holomorf bir dönüşüme deforme edilebilir [@forstneric2023, Teorem 1.2]. İspat [@forstneric2017] kitabındadır. $Y = \mathbb{C}$ için koşul, dışbükey kümeler için Runge teoremidir. İki noktası çıkarılmış düzlem bir Oka manifoldu değildir, çünkü değerleri onda olan bütün tam fonksiyonlar sabittir (küçük Picard teoremi, @sec:laur-essential).

::: figure fig:stei-oka {fig=n15-stei-oka width=0.85}
$X$ üzerindeki bir demetin kesitleri, bir doğru üzerinde çizilmiş olarak. Her düşey doğru bir liftir. Sürekli bir $\sigma_0$ kesiti, sürekli kesitlerden geçerek, holomorf bir $\sigma_1$ kesitine deforme edilir.
:::

Bir *K3 yüzeyi*, basit bağlantılı olan ve sıfırı olmayan $(2, 0)$ türünden bir holomorf formu bulunan, $2$ boyutlu, kompakt, bağlantılı bir karmaşık manifolddur. 23 Eylül 2026 tarihli bir ön baskı, her K3 yüzeyinin bir Oka manifoldu olduğunu iddia ediyor [@openai2026k3].

## Shafarevich'in bir sorusu

$Y$, $\mathbb{P}^N$'nin bağlantılı ve kapalı bir altmanifoldu, $X$ de onun evrensel örtüsü olsun. Shafarevich, $X$'in her zaman holomorf dışbükey olup olmadığını sordu. Özel bir durum, $X$'in pozitif boyutlu kompakt analitik alt kümesi yoksa bir Stein manifoldu olup olmadığı sorusudur. İki ön baskı, iki cevabın da hayır olduğunu iddia ediyor. 23 Eylül 2026 tarihli birincisi, $X$ holomorf dışbükey olmayacak biçimde $2$ boyutlu bir $Y$ olduğunu iddia ediyor [@openai2026shafsurface]. 5 Ekim 2026 tarihli ikincisi, $X$'in pozitif boyutlu kompakt analitik alt kümesi olmayacak ve $X$ bir Stein manifoldu olmayacak biçimde $4$ boyutlu bir $Y$ olduğunu iddia ediyor [@openai2026shaffourfold].

::: check chk:stei-further
1. $\{zw = 1\}$ üzerinde, $z \in \mathbb{C} \setminus \{0\}$ koordinatıyla, kesin çoklu alt harmonik bir tüketme fonksiyonu bulun.
2. Hangi $n$'ler için $\lfloor 3n/2 \rfloor + 1$, $2n + 1$'den küçüktür?
3. @sec:stei-consequences kısmındaki hangi teorem, @thm:stei-bundles teoreminin $r = 1$ durumudur? Orada vektör demetlerini hangi grup sınıflandırır?
:::
