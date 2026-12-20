---
title: Notlar
source: content/G4-manifolds/09-integration-stokes/notes.md
source_hash: "d61a85e1"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

@sec:stk-classical kısmındaki teoremler fizikten doğdu. Gauss, bir elipsoidin çekimini hesaplamak için 1813'te diverjans teoreminin bazı hâllerini ispatladı [@gauss1813]. Green, potansiyel için özdeşliklerini 1828'de ispatladı [@green1828]. Ostrogradsky ise diverjans teoremini genel bir cisim için ispatladı. Teoremi 1826 ve 1827'de Paris'te sundu, 1828'de St Petersburg'da ısı akışı üzerine bu teoremi kullanan bir makale okudu ve bu makaleyi 1831'de yayımladı [@ostrogradsky1831]. Gauss 1827'de ayrıca bir yüzeyin eğriliğini, yüzeyin küredeki görüntüsünün alanı ile tanımladı [@gauss1827]. Bu, @sec:stk-link-g3 kısmına giden ilk adımdır.

Bir yüzey ile kenarı arasındaki teorem ilk olarak Thomson'dan Stokes'a 2 Temmuz 1850 tarihli bir mektupta göründü. Stokes bu teoremi Şubat 1854'te Cambridge'deki Smith Ödülü sınavının 8. sorusu olarak sordu [@stokes1905] ve teoremle Stokes'ın adı kaldı (@exr:stk-katz1979). Katz bu tarihi ayrıntılı olarak anlatır [@katz1979].

Volterra 1889'da [@volterra1889] ve Poincaré 1899'da [@poincare1899] $n$ boyutlu manifoldlar üzerinde daha yüksek mertebeden integraller yazdılar. Bir bölge üzerinde türetilmiş bir ifadenin integralinin, sınırı üzerindeki integrale eşit olduğunu ifade ettiler. Cartan formüle bugünkü biçimini, $\int_M d\omega = \int_{\partial M} \omega$, dış türeviyle verdi [@cartan1945]. Spivak'ın 1965 tarihli kısa kitabı bu ifadeyi çok değişkenli ilk dersin hedefi yaptı [@spivak1965] ve Munkres daha uzun bir işlemeyle onu izledi [@munkres1991].

Jordan 1887'de düzlem eğrileri için ayırma teoremini ifade edip ispatladı [@jordan1887]. Brouwer ise onu 1911'de $\mathbb{R}^n$ içindeki topolojik küreler için ispatladı [@brouwer1911c]. Samelson'ın 1969 tarihli notu, $\mathbb{R}^n$'nin kapalı alt kümesi olan her hiperyüzeyin yönlendirilebilir olduğunu ispatladı [@samelson1969]. Bu bölüm, kompakt hâli onun fikriyle ispatlar (@exr:stk-samelson1969).

## Buradan nereye

Bölüm 10, kapalı formların tam formlara göre bölümü olan de Rham kohomolojisini kurar. Stokes teoremi ilk değişmezlerini verir: $\int_{S^1} d\theta = 2\pi$ integrali $H^1(S^1) \ne 0$ olduğunu, $4\pi$ alanı ise $H^2(S^2) \ne 0$ olduğunu gösterir. Kompakt, bağlantılı, yönlendirilmiş bir manifold üzerindeki integral $H^n(M) \cong \mathbb{R}$ izomorfizmasını verir ve bu tür manifoldlar arasındaki bir dönüşümün derecesi bir tam sayı olur. Bölüm 12, bir Lie grubunun sol ötelemelerinin koruduğu hacim formlarını kurar (@exr:stk-lie-orientable alıştırmasındaki gibi) ve bunlarla $SO(3)$ üzerinde integral alır. Riemann geometrisi olan G8, @sec:stk-riemannian kısmındaki diverjans teoremini Laplace-Beltrami operatörüyle kullanır ve kompakt yüzeyler için Gauss-Bonnet teoremini @sec:stk-link-g3 kısmındaki bağlantı formuyla ispatlar.

## Başka kitaplar

[@lee2013, Bölüm 15 ve 16] en yakın kaynaktır. Bölüm 15 yönlendirmeleri, yönlendirme çift örtüsünü ve sınır yönlendirmesini işler. Bölüm 16 ise formların integralini alır ve Stokes teoremini, köşeli manifoldlar için de ispatlar. [@spivak1965, Bölüm 4] Stokes teoremini tekil zincirler için, Bölüm 5 ise $\mathbb{R}^n$ içindeki sınırı olan manifoldlar için ispatlar. [@guillemin1974, Bölüm 4] $\mathbb{R}^n$ içindeki manifoldlar üzerinde formların integralini alır ve onun Bölüm 2'si Jordan-Brouwer teoremini mod $2$ derece ile ispatlar.

Mathlib, bir modülün yönlendirmelerini `Orientation` olarak ve analizin temel teoremini `intervalIntegral.integral_eq_sub_of_hasDerivAt` olarak içerir (@exr:stk-lean) [@mathlib2026]. $\mathbb{R}^{n+1}$ içindeki bir kutu üzerinde diverjans teoremi `MeasureTheory.integral_divergence_of_hasFDerivAt_off_countable` olarak vardır. Mathlib'de henüz manifoldların yönlendirmeleri, bir formun bir manifold üzerindeki integrali ve manifoldlar için Stokes teoremi yoktur.
