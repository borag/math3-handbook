---
title: "Bağlantı: en dik iniş ve eşlenik gradyanlar"
source: content/C4-optimization/06-gradient-descent/08-gdes-link-c1.md
source_hash: "56e2c237"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

C1 ve C3, simetrik pozitif tanımlı bir $Ax = b$ sistemini, aslında bu bölümün yöntemlerinin başka sözlerle anlatımı olan yinelemelerle çözer. Bu kısım iki bakışı yan yana koyar ve eşlenik gradyanların neyi kazandırdığını gösterir. Sonraki bölümler bu kısma dayanmaz.

## Minimizasyon olarak doğrusal sistemler {#sec:gdes-link-cg link=C1,C3}

$A$ simetrik pozitif tanımlı olsun. C1'deki @prop:itm-quadratic gereğince @eq:itm-quadratic ile verilen $f(x) = \frac12 x^{\mathsf T} A x - b^{\mathsf T} x$ kuadratik fonksiyonunun gradyanı $Ax - b = -r$'dir, yani artığın eksisidir. Minimum noktası $x^* = A^{-1} b$ çözümüdür ve $f(x) - f^* = \frac12 \lVert x - x^* \rVert_A^2$ olur. Sabitleri $\mu = \lambda_{\min}(A)$ ve $L = \lambda_{\max}(A)$'dir, bu yüzden $\kappa$, $A$'nın norm 2'deki koşul sayısıdır.

| Bu bölüm | C1 ve C3 |
| --- | --- |
| $\nabla f(x)$ gradyanı | artığın eksisi, $-r = Ax - b$ |
| $f(x) - f^*$ farkı | $e = x^* - x$ olmak üzere $\frac12 \lVert e \rVert_A^2$ |
| sabit $t$ adımlı gradyan inişi | $\alpha = t$ ile Richardson yöntemi |
| kesin doğru araması | en dik iniş |
| devirli koordinat inişi | Gauss-Seidel yöntemi |
| $t = 1$ ile $\mathrm{diag}(A)^{-1/2}$ ölçeklemesi | Jacobi yöntemi |

Sabit adımla gradyan inişi $x_{k+1} = x_k + t r_k$ olur; bu, C3'teki [[richardson-iteration|Richardson yinelemesi]]dir (@def:cit-richardson). @prop:cit-richardson-optimal içindeki en iyi adım $2/(\lambda_{\min} + \lambda_{\max})$'dir ve spektral yarıçap $(\kappa - 1)/(\kappa + 1)$ olur. Bu, $\mu = \lambda_{\min}$ ve $L = \lambda_{\max}$ ile @prop:gdes-optimal-step önermesidir. Kesin doğru aramasıyla gradyan inişi, C1'deki en dik iniştir (@def:itm-steepest-descent); onun @eq:itm-line-search adımı, $p = r$ ile `Exact` fonksiyonunun adımıdır. O zaman @thm:itm-descent-rate gereğince $\lVert e_{k+1} \rVert_A \le \frac{\kappa - 1}{\kappa + 1} \lVert e_k \rVert_A$ olur. $f - f^* = \frac12 \lVert e \rVert_A^2$ olduğundan A-normu için $q$ hızı, fark için $q^2$ hızıdır; bu da @prop:gdes-exact-line-search önermesidir. @fig:itm-zigzag içindeki resim, @fig:gdes-opening içindeki resimle aynı zikzakı gösterir.

### Eşlenik gradyanlar

Gradyan inişi unutkandır: $x_{k+1}$, $x_k$'ye bağlıdır, daha öncekilerin hiçbirine bağlı değildir. [[conjugate-gradient|Eşlenik gradyan yöntemi]] bir vektör daha, yani önceki yönü saklar ve her yeni yönü öncekilerin hepsine A-eşlenik yapar. @thm:nla-cg-optimal gereğince, $x_0 = 0$ için $x_k$ yinelemesi hatanın A-normunu $\mathcal{K}_k(A, b)$ Krylov uzayı üzerinde minimize eder, yani $f$'yi orada minimize eder. Herhangi $t_0, \dots, t_{k-1}$ adımlarıyla gradyan inişinde $e_k = (I - t_{k-1} A) \cdots (I - t_0 A) e_0$ olur ve $x_k$ aynı uzayda yer alır. Bu yüzden $k$. adımda eşlenik gradyanlar, en iyi $k$ adımla yapılan gradyan inişi kadar ya da ondan daha iyidir.

@thm:itm-cg-chebyshev sınırı şudur:
$$ \lVert e_k \rVert_A \le 2 \Bigl( \frac{\sqrt\kappa - 1}{\sqrt\kappa + 1} \Bigr)^k \lVert e_0 \rVert_A , $$
yani @eq:itm-cg-bound sınırı. Bir adımın çarpanı yaklaşık $1 - 2/\sqrt\kappa$'dır; en iyi sabit adımlı gradyan inişinde ise bu çarpan $1 - 2/\kappa$'dır. Her iki yöntemde de bir adım, $A$ ile bir çarpıma mal olur. Tablo, hatanın A-normunu $10^{-6}$ çarpanıyla küçültmek için sınırların gerektirdiği adım sayılarını verir.

| $\kappa$ | $1/L$ adımı, $1 - 1/\kappa$ çarpanı | en iyi adım ya da en dik iniş | eşlenik gradyanlar |
| --- | --- | --- | --- |
| $10^2$ | $1375$ | $691$ | $73$ |
| $10^4$ | $138\,149$ | $69\,078$ | $726$ |

Kazanç, yaklaşık $\sqrt\kappa$ büyüklüğünde bir çarpandır. Bölüm 7, genel $L$-pürüzsüz kuvvetli dışbükey fonksiyonlar için $\kappa$ yerine $\sqrt\kappa$'ya ulaşır. C3'teki Chebyshev yinelemesi (@thm:cit-chebyshev-semi) buna en yakın olandır: sabit katsayıları $\lambda_{\min}$ ve $\lambda_{\max}$ değerlerini gerektirir, tıpkı Bölüm 7'nin $\mu$ ve $L$ değerlerini gerektirmesi gibi. Eşlenik gradyanlar katsayılarını iç çarpımlardan hesaplar ve ikisine de ihtiyaç duymaz.

C3 sınırı yeniden ispatlar (@cor:cgm-kappa-bound) ve bir [[preconditioner|ön koşullandırıcı]] olan $M$ ile uygular; bu durumda $\kappa(A)$ yerine $\kappa(M^{-1} A)$ gelir. @sec:gdes-practice kısmındaki ölçekleme, gradyan inişi için aynı fikirdir. $DD^{\mathsf T} = \mathrm{diag}(A)^{-1}$ ve $t = 1$ ile @eq:gdes-scaled adımı $x_{k+1} = x_k + \mathrm{diag}(A)^{-1} r_k$ olur. Bu, C1'deki [[jacobi-iteration|Jacobi yöntemi]]dir (@def:itm-jacobi). @eq:gdes-contraction-factor ve @exr:gdes-quadratic-steps alıştırmasındaki akıl yürütme gereğince yöntem, ancak ve ancak $\mathrm{diag}(A)^{-1} A$'nın özdeğerlerinin hepsi $2$'den küçükse her başlangıçtan yakınsar. Yani Jacobi yöntemi simetrik pozitif tanımlı bir $A$ için başarısız olabilir: $1$ adımı fazla uzun olabilir.

### En küçük kareler

$f(x) = \frac12 \lVert Ax - b \rVert^2$ için gradyan $A^{\mathsf T}(Ax - b)$'dir. Gradyan inişi, @thm:normal-equations içindeki $A^{\mathsf T} A x = A^{\mathsf T} b$ normal denklemlerine uygulanan Richardson yöntemidir. Bu, @sec:gdes-least-squares kısmındaki Landweber yinelemesidir ve @prop:gdes-least-squares-constants gereğince $\kappa(f) = \kappa(A)^2$ olur. Normal denklemlere uygulanan ve $A^{\mathsf T} A$ oluşturulmadan çalıştırılan eşlenik gradyanlar [[cgnr|CGNR]] yöntemidir; CGLS (@alg:cgm-cgls) onu çalıştırmanın dikkatli bir yoludur. @prop:cgm-cgnr-rate gereğince her adım için çarpanları, $\kappa = \kappa(A)$ olmak üzere $(\kappa - 1)/(\kappa + 1)$'dir. Bu yüzden Landweber yinelemesinin $\kappa(A)^2$ mertebesinde adım gerektirdiği yerde CGLS, $\kappa(A)$ mertebesinde adım gerektirir. [[lsqr|LSQR]] (@alg:cgm-lsqr) kesin aritmetikte aynı yinelemeleri verir (@thm:cgm-lsqr-cgls) ve kayan noktalı aritmetikte daha iyi davranır. CGLS ve LSQR, @fig:gdes-least-squares içindeki yarı yakınsamayı da gösterir ve erken durdurma onları düzenlileştirme yöntemlerine dönüştürür [@hansen2010].

Küçük ve yoğun bir $A$ için bir ayrışım daha iyidir. Artık küçük olduğunda QR ayrışımı $\kappa(A) u$ mertebesinde bir hata verir, normal denklemler ise $\kappa(A)^2 u$ mertebesinde. $\kappa(f) = \kappa(A)^2$ ile @eq:gdes-rounding yuvarlama tabanı ikinci mertebedendir, bu yüzden Landweber yinelemesi en iyi ihtimalle normal denklemlerin doğruluğuna ulaşır.

Gradyan yöntemleri yine de dört durumda doğru araçtır.

- Matris büyük ve seyrektir ya da yalnızca $Av$ ve $A^{\mathsf T} w$ değerlerini hesaplayan bir program olarak verilmiştir; bir ayrışım çok fazla bellek gerektirirdi.
- Düşük bir doğruluk yeterlidir ya da düzenlileştirme erken durdurmadır.
- Değişkenler kısıtlıdır, örneğin bir kutuya ya da bir simplekse. İzdüşümlü gradyan (@sec:gdes-projected) böyle kümelerle başa çıkar, eşlenik gradyanlar çıkamaz.
- Fonksiyon kuadratik değildir. Bu bölümün hızları yalnızca pürüzsüzlük ve dışbükeylik gerektirir, eşlenik gradyanlar ise kuadratik fonksiyonlar için bir yöntemdir. Eşlenik gradyanların doğrusal olmayan çeşitleri vardır [@nocedal2006].

### Koordinat inişi ve Gauss-Seidel

Devirli sırada, $f$ üzerinde bir koordinat inişi adımı $(Ax - b)_i = 0$ yapar, yani diğer koordinatların en yeni değerleriyle şunu kurar:
$$ x_i \leftarrow \frac{1}{a_{ii}} \Bigl( b_i - \sum_{j \ne i} a_{ij} x_j \Bigr) $$
Bir tarama, [[gauss-seidel-iteration|Gauss-Seidel yöntemi]]nin bir @eq:itm-gauss-seidel adımıdır. C1, her simetrik pozitif tanımlı $A$ için yakınsamayı özdeğerlerin incelenmesiyle ispatlar (@prop:itm-gauss-seidel-spd). Bu bölüm, adım için neden hiçbir koşula gerek olmadığını açıklar: her adım bir doğru boyunca kesin bir minimizasyondur ve @eq:gdes-coordinate-decrease gereğince $f$'yi $g_i^2 / (2 a_{ii})$ kadar düşürür. Jacobi yöntemi, fazla uzun olabilen ölçeklenmiş bir gradyan adımıdır.

Ardışık aşırı gevşetme de aynı çerçeveye uyar: her koordinat adımını bir $\omega$ çarpanıyla çarpar ve @eq:gdes-coordinate-decrease için yapılan hesabın aynısı şunu verir:
$$ f\Bigl( x - \omega \frac{g_i}{a_{ii}} e_i \Bigr) = f(x) - \omega (2 - \omega) \frac{g_i^2}{2 a_{ii}} . $$
Her adım ancak ve ancak $0 < \omega < 2$ ise $f$'yi düşürür; bu, C1'deki Ostrowski-Reich teoreminin (@thm:itm-ostrowski-reich) koşuludur.

::: check chk:gdes-link-c1
$A$, köşegeninde $1$, diğer her yerde $0.9$ bulunan $3 \times 3$ matris olsun. $A$'nın pozitif tanımlı olduğunu gösterin. $\mathrm{diag}(A)^{-1} A$'nın özdeğerlerini bulun ve Jacobi yönteminin her başlangıç için yakınsayıp yakınsamadığına karar verin. Gauss-Seidel yöntemi yakınsar mı?
:::
