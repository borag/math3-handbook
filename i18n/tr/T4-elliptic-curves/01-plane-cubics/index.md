---
title: Düzlem kübikleri ve kiriş-teğet kuralı
source: content/T4-elliptic-curves/01-plane-cubics/index.md
source_hash: "f9a977ab"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Diofantos'un Arithmetica adlı kitabındaki bir problem, 2 eklendiğinde küp olan bir kare arar. $25 + 2 = 27$ cevabı, $y^2 = x^3 - 2$ eğrisi üzerinde $(3, 5)$ noktasını verir. Bachet, 1621'de Yunanca metni Latince çevirisiyle birlikte bastırdı ve şerhinde bu tek noktadan yeni rasyonel noktalar buldu [@bachet1621]. Eğrinin $(3, 5)$ noktasındaki teğeti eğriyi bir noktada daha keser ve bu nokta $(129/100, 383/1000)$ noktasıdır. Böylece şu eşitlik sağlanır:
$$ \left( \frac{383}{1000} \right)^2 + 2 = \left( \frac{129}{100} \right)^3 , $$
nitekim $146\,689 + 2\,000\,000 = 2\,146\,689 = 129^3$ olur. @fig:cubc-opening eğriyi, teğeti ve yeni noktayı gösteriyor.

::: figure fig:cubc-opening {fig=t4-cubc-opening width=0.8}
$y^2 = x^3 - 2$ eğrisinin gerçek noktaları. $(3, 5)$ noktasındaki teğetin eğimi $27/10$'dur ve teğet eğriyi $(129/100, 383/1000)$ noktasında yeniden keser. $(129/100, -383/1000)$ yansıma noktası da eğri üzerindedir; @sec:cubc-chord-tangent bu noktaya $(3, 5) + (3, 5)$ der.
:::

Bir doğru bir kübiği üç noktada keser. Bu yüzden iki rasyonel nokta, ya da bir nokta ve onun teğeti, üçüncü bir nokta verir. Bu, kiriş-teğet kuralıdır; Bölüm 2 onu bir grup işlemine dönüştürür. Kısım 1.2 ve 1.3 sonsuzdaki noktaları ve katlılığı kurar, Kısım 1.4 kuralın işlemediği kübikleri bulur, Kısım 1.5 kuralı ifade eder. Kısım 1.6, rasyonel noktası olan bir koniğin aksine, $y^2 = x^3 - x$ eğrisinin rasyonel fonksiyonlarla parametrelenemediğini gösterir.

T4 boyunca dört eğri karşımıza çıkar:

- $y^2 = x^3 - 2$, Diofantos'un $(3, 5)$ noktasıyla;
- $y^2 = x^3 + 1$, altı rasyonel noktasıyla: $O$, $(-1, 0)$, $(0, \pm 1)$, $(2, \pm 3)$;
- $y^2 = x^3 - x$, yalnızca $O$, $(0, 0)$ ve $(\pm 1, 0)$ rasyonel noktalarıyla;
- $y^2 + y = x^3 - x$, üzerinde $P = (0, 0)$ noktasının katları $2P, 3P, \dots$ sırasıyla $(1, 0)$, $(-1, -1)$, $(2, -3)$, $(1/4, -5/8)$, $(6, 14)$ ve böyle devam eder.

Burada $O$ sonsuzdaki noktadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- projektif düzlemde hesap yapmak; kesişim katlılıklarını, teğetleri ve bükümleri bulmak;
- tekil noktaları bulmak ve diskriminanta bakarak $y^2 = f(x)$ eğrisinin tekil olmayan bir eğri olup olmadığına karar vermek;
- $P * Q$ ve $P + Q$ işlemlerini elle ve Go ile hesaplamak;
- $y^2 = x^3 - x$ eğrisinin rasyonel bir parametrelemesi olmadığını ispatlamak.

## Ön koşullar

T1, Bölüm 9'dan bir eğrinin [[rational-point|rasyonel noktalarını]] ve bir koniğin bir noktasından geçen doğruyu (@prop:dio-conic-line), $y^2 = x^3 - 2$ denklemini (@prop:dio-mordell-minus-two) ve Fermat'nın [[infinite-descent|sonsuz inişini]] bilmeniz gerekir. İniş, $x^4 \pm y^4 = z^2$ denklemlerini dışlar (@thm:dio-fermat-four, @lem:dio-four-minus) ve Fermat'nın dik üçgen teoremini verir (@thm:dio-right-triangle). A5'ten [[formal-derivative|formal türevi]] (@def:sepn-formal-derivative) ve [[multiple-root|katlı kökleri]] (@thm:sepn-multiple-root), [[polynomial-discriminant|polinomun diskriminantını]] (@def:cgal-discriminant, @prop:cgal-cubic-formula), [[finite-field|sonlu cisimleri]] (@def:ffld-finite-field), [[algebraic-closure|cebirsel kapanışı]] (@def:aclo-closure) ve [[purely-transcendental-extension|saf aşkın genişlemeleri]] çember ve Lüroth teoremiyle birlikte (@def:aclo-pure, @prop:aclo-circle, @thm:aclo-luroth) bilmeniz gerekir. A1'den [[homogeneous-coordinates|homojen koordinatları]] (@def:homogeneous-coordinates) ve $K^3$ uzayının alt uzaylarını bilmeniz gerekir. N5, Bölüm 13'teki eliptik eğriler yalnızca notlarda geçer.
