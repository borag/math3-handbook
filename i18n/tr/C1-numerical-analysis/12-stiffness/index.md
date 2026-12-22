---
title: "Katılık, kararlılık bölgeleri ve ikinci Dahlquist engeli"
source: content/C1-numerical-analysis/12-stiffness/index.md
source_hash: "061add67"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Her $\lambda > 0$ için
$$ y' = -\lambda \, (y - \cos t) - \sin t , \qquad y(0) = 1 , $$ {#eq:stf-opening}
denkleminin çözümü aynıdır: $y = \cos t$. Bu denklemi $[0, 10]$ aralığında, Bölüm 10'daki Dormand-Prince çifti ile bu bölümdeki 5. mertebeden Radau IIA yöntemiyle çözün. İkisinde de adım uzunluğu kontrolünü $10^{-6}$ toleransıyla kullanın. Adım sayıları @fig:stf-opening içindeki resimdedir. $\lambda = 1$ için açık çift 36 adım gerektirir. $\lambda = 10^{4}$ için çözüm aynı pürüzsüz eğri olduğu hâlde 30217 adım gerektirir. Kapalı yöntem ise beş $\lambda$ değerinin hepsi için 8 ile 22 arasında adım gerektirir.

::: figure fig:stf-opening {fig=c1-stf-opening width=0.8}
@eq:stf-opening denklemi için $10^{-6}$ toleransında $[0, 10]$ aralığındaki kabul edilen adımların sayısı, $\lambda$'ya karşı, logaritmik ölçeklerle. Dormand-Prince çifti (vurgulu) 36, 143, 609, 3258 ve 30217 adım gerektirir; büyük $\lambda$ için bu yaklaşık $3 \lambda$ eder. 5. mertebeden Radau IIA yöntemi (siyah) 15, 22, 17, 11 ve 8 adım gerektirir. İkisi de $\cos 10$ değerinden en çok $2 \cdot 10^{-6}$ farkla biter.
:::

Açık yöntem küçük adımları doğruluk için atmaz; onları, daha büyük bir adım yöntemi kararsız yaptığı için atar. $-\lambda y$ terimi yakındaki her çözümü $\lambda$ hızıyla $\cos t$ çözümüne çeker. Açık bir yöntem bu çekimi ancak $h \lambda$ küçükken doğru izler. Böyle hızlı sönen bileşenleri olan problemlere katı problemler denir. Bunlar kimyasal kinetikten, devrelerden ve ısı denkleminin uzayda ayrıklaştırılmasından gelir ve uygulamalarda yaygındır.

Bu bölüm bir yöntemin kararlılığını her $z = h \lambda$ için tek bir sayıyla ölçer: bir adımın $y' = \lambda y$ denkleminin çözümünü çarptığı çarpan. Yöntemin çözümlerin büyümesine izin vermediği $z$ değerlerinin kümesi onun kararlılık bölgesidir. Bölüm 10'daki Runge-Kutta yöntemlerinin ve Bölüm 11'deki çok adımlı yöntemlerin bölgelerini hesaplarız. Bölgesi bütün sol yarı düzlemi içeren yöntemlere A-kararlı denir. Bunlar katı doğrusal problemlerde her uzunlukta adım atabilir. Açık yöntemler hiçbir zaman A-kararlı değildir. Dahlquist 1963'te A-kararlı doğrusal çok adımlı bir yöntemin mertebesinin en çok 2 olduğunu ispatladı; bu ikinci engeli eksiksiz ispatlayacağız. Kapalı Runge-Kutta yöntemleri bu engeli aşar: $s$ aşamalı Gauss yöntemlerinin mertebesi $2s$, Radau IIA yöntemlerinin mertebesi $2s - 1$'dir ve ikisi de A-kararlıdır.

Programlar `examples/C1/stiff/` içindedir, şekil programları ise `figs/C1/` içindedir. Paket, `examples/C1/ode/` içindeki açık çözücüleri kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- katı bir problemi Jacobi matrisinin özdeğerlerinden ve açık bir çözücünün davranışından tanımak;
- bir Runge-Kutta yönteminin kararlılık fonksiyonunu tablosundan hesaplamak ve kararlılık bölgesini çizmek;
- doğrusal çok adımlı bir yöntemin kararlılık bölgesini sınır eğrisiyle bulmak;
- bir yöntemin A-kararlı, L-kararlı ya da A($\alpha$)-kararlı olup olmadığına karar vermek;
- açık Runge-Kutta yöntemlerinin A-kararlı olmadığını ve A-kararlı doğrusal çok adımlı yöntemlerin mertebesinin en çok 2 olduğunu ispatlamak;
- kolokasyon yöntemleri kurmak ve bunların doğrusal problemlerdeki kararlılık fonksiyonlarını ve mertebelerini bulmak;
- katı bir sistemi, basitleştirilmiş Newton yinelemeleri kullanan kapalı bir Runge-Kutta yöntemiyle çözmek ve kapalı Runge-Kutta ile BDF kodları arasında seçim yapmak.

## Ön koşullar

Bölüm 10'dan [[initial-value-problem|başlangıç değer problemlerini]], @eq:osm-runge-kutta biçimindeki [[runge-kutta-method|Runge-Kutta yöntemlerini]] ve onların [[butcher-tableau|Butcher tablolarını]], [[classical-runge-kutta-method|klasik Runge-Kutta yöntemini]], [[step-size-control|adım uzunluğu kontrolü]] (@sec:osm-step-control) ile Dormand-Prince çiftini ve adımlar için Newton yöntemiyle birlikte @sec:osm-implicit içindeki [[implicit-euler-method|kapalı Euler]] ve [[trapezoidal-method|yamuk yöntemlerini]] bilmeniz gerekir. Bölüm 11'den @eq:lmm-method biçimindeki [[linear-multistep-method|doğrusal çok adımlı yöntemleri]] ve onların @eq:lmm-rho-sigma ile verilen [[characteristic-polynomials-lmm|karakteristik polinomlarını]], [[error-constant|hata sabitini]] (@def:lmm-error-constant), [[root-condition|kök koşulunu]] (@def:lmm-root-condition), Adams yöntemlerini ve @eq:lmm-bdf ile verilen [[backward-differentiation-formula|geriye doğru türev formüllerini]] bilmeniz gerekir. Bölüm 6'dan pozitif ağırlıklarıyla [[gaussian-quadrature|Gauss kuadratürünü]] (@def:qdr-gauss) bilmeniz gerekir. A1'den [[eigenvalue|özdeğerleri]] ve [[diagonalizable|köşegenleştirilebilir]] matrisleri, N2'den [[jacobian-matrix|Jacobi matrisini]] bilmeniz gerekir. Karmaşık analizden holomorf fonksiyonlar için maksimum modül ilkesini ve [[harmonic-function|harmonik fonksiyonlar]] için minimum ilkesini bilmeniz gerekir.
