---
title: Notlar
source: content/S23-vectors-and-complex-numbers/03-dot-product/notes.md
source_hash: "3645a236"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

İç çarpım, William Rowan Hamilton'ın 1843 tarihli kuaterniyonlarından doğdu. Hamilton iki vektörü kuaterniyon olarak çarptı ve çarpımın iki parçası vardı. Sayı kısmı eksi işaretli iç çarpımdı, vektör kısmı ise Bölüm 5'teki vektörel çarpımdı [@crowe1967]. Hermann Grassmann, 1844 tarihli çalışmasında iki yönlü doğru parçasının bir iç çarpımını bağımsız olarak tanımlamıştı [@crowe1967].

1880'lerde Josiah Willard Gibbs, fizikte kullanmak için Hamilton'ın çarpımını iki ayrı çarpıma böldü. Birincisini bir noktayla yazdı ve ona doğrudan çarpım dedi [@crowe1967]. Oliver Heaviside elektrik üzerine çalışmasında aynısını yaptı. $\mathbf{u} \cdot \mathbf{v}$ gösterimi Gibbs'ten gelir.

## Buradan nereye

Bölüm 4, bir doğruya dik bir vektörü, yani normal vektörü, doğrunun denklemini yazmak için kullanır ve herhangi bir noktanın bir doğruya uzaklığını bir izdüşümle hesaplar. Bölüm 5, iç çarpımı üç bileşene genişletir. Kurallar ve açı formülü aynı kalır. Bölüm 7'de iç çarpım, iki karmaşık sayının çarpımının içinde yeniden karşımıza çıkar.

A1 Doğrusal Cebir'de $n$ sayıdan oluşan iki listenin iç çarpımı $u_1 v_1 + u_2 v_2 + \dots + u_n v_n$ olur. Uzunluk ve açı bu çarpımdan tanımlanır ve @rem:dot-bound açıklamasındaki eşitsizlik, resme ihtiyaç duymayan bir ispatla Cauchy-Schwarz eşitsizliği hâline gelir. @def:dot-projection tanımındaki izdüşüm, bir düzleme ya da daha büyük bir uzaya izdüşüme dönüşür. Bu, bir doğruyu verilere uydurmak için kullanılan en küçük kareler yönteminin ana aracıdır.

Bu kitabın Lean kütüphanesinde iç çarpım, Mathlib'in iç çarpımıdır ve $\langle \mathbf{u}, \mathbf{v} \rangle$ diye yazılır. @prop:dot-rules önermesindeki kurallar, bir iç çarpım uzayının aksiyomlarıdır.

## Başka kitaplar

Strang [@strang2023, Kısım 1.2], doğrusal cebire uzunluklar ve iç çarpımlarla başlar ve açı formülünü başka bir yolla ispatlar. Strang ve Herman [@strang2016, Kısım 2.3], fizikten iş ve izdüşüm üzerine birçok örnek verir. Hefferon [@hefferon2020, Bölüm 1, Kısım II], uzunluğu ve açıyı herhangi sayıda bileşeni olan vektörler için tanımlar. Rusczyk'in kitabı [@rusczyk2009], iç çarpımın geometri bilgilerini ispatladığı zor problemler içerir. Coxeter ve Greitzer [@coxeter1967], üçgenin yükseklikleri teoremini vektörsüz ispatlar.
