---
title: "Notlar"
source: content/N11-elliptic-equations/05-maximum-principles/notes.md
source_hash: "fc879f9a"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Hopf, genel operatörler için güçlü maksimum ilkesini 1927'de, altı sayfalık bir makalede ispatladı [@hopf1927b]. İspat yalnızca sınırlı katsayılar gerektirir ve bir halkadaki karşılaştırması bugün de alışılmış ispattır. Normal türev üzerine lemmayı 1952'de yayımladı [@hopf1952]. Bernstein'ın 1915 tarihli teoremi, düzlemin tamamı üzerindeki bir minimal grafiğin düz olduğunu söyler [@bernstein1915].

Hareketli düzlemlerde yansıtmanın kökeni geometridedir. Alexandrov onu, ortalama eğriliği sabit olan kapalı gömülü bir yüzeyin küre olduğunu göstermek için kullandı [@alexandrov1962]. Serrin 1971'de onu diferansiyel denklemlere getirdi. Bir borudaki sıvının akışı üzerine bir sorudan gelen, @exr:emx-serrin alıştırmasındaki iddiayı ispatladı [@serrin1971]. Gidas, Ni ve Nirenberg 1979'da @thm:emx-moving-planes teoremini ispatladılar ve başka pek çok durum verdiler [@gidas1979]. Berestycki ve Nirenberg sınırın incelenmesinin yerine küçük bölgeler için ilkeyi koydular [@berestyckinirenberg1991]. Bizim ispatımız onları izler. Coffman, bir dairesel halkadaki radyal olmayan çözümleri buldu [@coffman1984].

## Buradan nereye

Bölüm 6'da @prop:emx-bound önermesindeki sınır, Schauder kestirimlerinden $\sup |u|$ içeren terimi kaldırır ve bu, $c \ge 0$ için Dirichlet probleminin çözümlerini verir. Bölüm 8, @ex:emx-threshold örneğindeki $\pi^2$ sayısının yerine $L$'nin esas özdeğerini koyar: maksimum ilkesi ancak ve ancak bu özdeğer pozitifse geçerlidir. Bölüm 10, $f$'nin yalnızca $L^n$'deki normuyla girdiği bir maksimum ilkesini ispatlar. Bölüm 11'de sınırdaki karşılaştırma fonksiyonları, kuazi doğrusal bir denklemin çözümünün gradyanını sınırlar.

Sürüklenme ne kadar büyük olabilir? $n \ge 3$ için @thm:emx-weak-solutions teoremindeki $b \in L^\infty$ koşulunun yerine $b \in L^n(U)$ konabilir. $b \in L^2(U)$ koşulu yetmez. $n \ge 3$, $\kappa > n - 2$ ve birim yuvarda $b = \kappa x / |x|^2$ olsun. O zaman $u = 1 - |x|^{\kappa - n + 2}$, $x \ne 0$ için $-\Delta u + b \cdot \nabla u = 0$'ı sağlar. $H_0^1(B_1)$'dedir, $C_c^\infty(B_1)$'deki test fonksiyonları için bir zayıf çözümdür ve $0$ değildir. Burada $|b| = \kappa / |x|$, her $q < n$ için $L^q$'dadır.

## Başka kitaplar

[@gilbargtrudinger2001, Bölüm 3], diverjans dışı biçimdeki operatörler için standart metindir. @exr:emx-cube alıştırmasındaki gradyan sınırı onda vardır. Zayıf çözümler için ilke, aynı test fonksiyonuyla, [@gilbargtrudinger2001, Kısım 8.1] içindedir. Zayıf ve güçlü ilke [@evans2010, Kısım 6.4] içinde birkaç sayfa tutar ve aynı kitapta Kısım 9.3 ve 9.5 yinelemeyi ve hareketli düzlemleri içerir. Han ve Lin'in kitabı [@hanlin2011, Bölüm 2] pek çok a priori sınır ile dar ve küçük bölgeler için olan biçimleri ekler.

Mathlib'de holomorf fonksiyonlar için maksimum modül ilkesi ve tek değişkenli fonksiyonlar için ikinci türev testi vardır [@mathlib2026]. Bu satırlar yazılırken orada eliptik operatörler için bir maksimum ilkesi bulamadık. @exr:emx-lean-maximum ilk bir adımdır.
