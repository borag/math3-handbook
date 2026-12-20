---
title: Notlar
source: content/G4-manifolds/08-forms-on-manifolds/notes.md
source_hash: "69cca5eb"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Grassmann 1844'te, çarpanların yerleri değiştirildiğinde işaret değiştiren, doğruların ve düzlemlerin bir çarpımına sahip olan, geniş büyüklükler cebirini kurdu [@grassmann1844]. Kitabı zor okunuyordu ve onu on yıllar boyunca çok az matematikçi izledi. @sec:dfm-alternating kısmındaki alterne tensörler ve kama çarpımı, onun çarpımlarının modern biçimidir.

Katlı integraller, formlara başka bir yoldan götürdü. Değişken değiştirmede $dx \, dy$ elemanı, @eq:dfm-top-change eşitliğindeki gibi, Jacobi determinantı ile işaretiyle birlikte değişir. Poincaré 1887'de iki karmaşık değişkenli fonksiyonların çift katlı integrallerini ve böyle bir integralin yalnızca sınırına bağlı olduğu koşulları inceledi [@poincare1887]. Bu koşullar, kapalı formların bir yuvar üzerinde tam olduğu önermesinin ilk durumlarıdır.

Cartan, diferansiyel formların ve dış türevin ilk tanımını Pfaff problemi üzerine 1899 tarihli makalesinde verdi [@cartan1899] (@exr:dfm-cartan1899). $\omega$'nın türetilmiş ifadesi için, bizim $d\omega$ dediğimiz şeyi, $\omega'$ diye yazdı. 1945 tarihli kitabında dış hesabı, diferansiyel denklem sistemleri ve geometri için bir araç hâline getirdi [@cartan1945]. $\mathcal{L}_X = d \, i_X + i_X \, d$ formülü onun adını taşır, ama bugünkü biçimine ancak Lie türevi 1930'larda tanımlandıktan sonra ulaştı.

Maxwell, elektromanyetik alan denklemlerini 1865'te yayımladı [@maxwell1865] (@exr:dfm-maxwell1865). Onları bileşenler için yirmi denklem olarak yazdı ve alanların ışık hızıyla dalga olarak yayılabileceğini buldu. @sec:dfm-maxwell kısmındaki biçim çok daha sonra, Minkowski ve Einstein'ın görelilik teorisiyle geldi. Onlar uzayı ve zamanı tek bir uzayda birleştirdi ve elektrik ile manyetik alanı tek bir tensör yaptı.

Hamilton, 1830'larda mekaniği, enerjiyi konumların ve momentumların bir fonksiyonu olarak alarak yazdı. Poincaré 1890 civarında, $\sum_i p_i \, dq^i$ ifadesinin kapalı bir eğri üzerindeki integralinin akış tarafından korunduğunu gördü. Cartan 1922'de bu tür integral değişmezlerini formlarla yazdı ve $\sum_i dq^i \wedge dp_i$ mekaniğin merkezi oldu. Spivak'ın 1965 tarihli kısa kitabı, formları ve Stokes teoremini lisans derslerine getirdi [@spivak1965].

## Buradan nereye

Bölüm 9 manifoldları yönlendirir ve en üst dereceden formların integralini alır. Oradaki Stokes teoremi, $\int_M d\omega = \int_{\partial M} \omega$, @prop:dfm-angle-form önermesindeki integralleri içerir ve $S^2$ için $4\pi$ alanını verir. Bu da alan formunun tam olmadığını gösterir. Bölüm 10, kapalı formları tam formlar modülünde alarak de Rham kohomolojisini kurar ve onu çember, simit ve küreler için hesaplar. Bölüm 12, bir Lie grubu üzerinde sol ötelemelerinin koruduğu formları bulur. @sec:dfm-forms kısmındaki $SO(3)$ üzerindeki formlar bunlara örnektir. C8, Klasik Mekanik, Lagrange ve Hamilton mekaniğini @sec:dfm-symplectic kısmındaki formlar üzerine kurar. G16, Simplektik Geometri, Darboux teoremini ispatlar ve simplektik manifoldları kendi başlarına inceler.

## Başka kitaplar

[@lee2013, Bölüm 14 ve 22] bu bölüm için en yakın kaynaktır. Alterne tensörleri, formları, dış türevi, Cartan formülünü, kapalı ve tam formları ve simplektik manifoldları kapsar. [@spivak1965, Bölüm 4], $\mathbb{R}^n$ üzerindeki formları ve integrallerini kısaca ele alır.

Mathlib'de alterne dönüşümler `AlternatingMap` olarak, bunların sürekli sürümü `ContinuousAlternatingMap` olarak ve bir modülün dış cebiri `ExteriorAlgebra` olarak bulunur [@mathlib2026]. Bir normlu uzay $E$ üzerindeki diferansiyel form, `E → E [⋀^Fin k]→L[ℝ] ℝ` dönüşümüdür ve dış türevi `extDeriv` ile verilir. `extDeriv_extDeriv` ve `extDeriv_extDeriv_apply` teoremleri $d \circ d = 0$ eşitliğini verir (@exr:dfm-lean). `extDeriv_pullback` ise normlu uzaylarda geri çekmeyle değişme özelliğini verir. Mathlib'de henüz manifoldlar üzerinde diferansiyel formlar, Cartan formülü ya da simplektik formlar yoktur.
