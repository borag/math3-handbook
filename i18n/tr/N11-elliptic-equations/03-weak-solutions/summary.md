---
title: "Özet"
source: content/N11-elliptic-equations/03-weak-solutions/summary.md
source_hash: "b817cef5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- $A \xi \cdot \xi \ge a_0 |\xi|^2$ ve $|A \xi| \le a_1 |\xi|$ ise bir $Lu = -\operatorname{div}(A \nabla u) + b \cdot \nabla u + cu$ operatörü düzgün eliptiktir (@def:ewk-elliptic). Bir zayıf çözüm, her $v \in H_0^1(U)$ için $a(u, v) = \ell(v)$'yi sağlar (@def:ewk-weak-solution).
- $A$'nın sıçradığı bir yüzeyde zayıf denklem iki koşul içerir: $u$ ve $A \nabla u \cdot \nu$ akısı süreklidir (@prop:ewk-transmission).
- Sağ taraflar, $H^{-1}(U)$'nun, $f_0, F$'nin $L^2$'de olduğu $f_0 - \operatorname{div} F$ elemanlarıdır (@prop:ewk-dual). Bir yüzey üzerindeki yük bunlardan biridir (@ex:ewk-surface-charge).
- Form, $\lVert u \rVert^2$'nin bir katı farkıyla koersiftir (@lem:ewk-energy). Demek ki büyük $\mu$ için $Lu + \mu u = \ell$'nin $H_0^1(U)$'da yalnız bir çözümü vardır. Sınırlı $U$, $b = 0$ ve $c \ge 0$ için kaydırma gerekmez (@thm:ewk-existence).
- Sınırlı $U$ için teklik varlığı gerektirir. Genel olarak $Lu = \ell$'nin, ancak ve ancak $\ell$ sonlu boyutlu $N^*$ uzayı üzerinde sıfırsa bir çözümü vardır (@thm:ewk-fredholm). $Lu = \mu u$'nun istisna olan $\mu$ sayılarının sonlu yığılma noktası yoktur (@cor:ewk-spectrum).
- Dirichlet koşulları uzayın içine konur. Neumann ve Robin koşulları doğaldır: $H^1(U)$'nun tamamıyla test etmekten çıkarlar (@thm:ewk-neumann, @prop:ewk-robin). Neumann problemi, toplamı $0$ olan veriler gerektirir.
- Simetrik $A$ için çözüm, bir enerjinin minimumudur (@prop:ewk-minimum).
- Aynı sınırlarla hemen her yerde $A_k \to A$ ise çözümler $H^1(U)$'da yakınsar (@prop:ewk-stability). Katsayılar salınıyorsa limitin katsayıları başkadır: ince katmanlar, katmanlara dik yönde harmonik ortalamalarıyla etki eder (@prop:ewk-harmonic-mean).
- Aynı yöntem $H_0^2(U)$'da $\Delta^2 u = f$'yi çözer, çünkü orada $\int_U |D^2 u|^2 \, dx = \int_U |\Delta u|^2 \, dx$'tir (@lem:ewk-hessian, @prop:ewk-plate).
- $u \in H^2(U)$ ise ve açılar $0$'dan uzak kalıyorsa doğrusal sonlu elemanların enerji hatası en çok $C h \lVert D^2 u \rVert$'dur. Hata her zayıf çözüm için $0$'a yakınsar (@thm:ewk-fem).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $L$ | ikinci mertebeden bir eliptik operatör | @sec:ewk-definition |
| $a_0$, $a_1$ | düzgün eliptik bir A matrisinin alt ve üst sınırı, a_0 ve a_1 olarak | @sec:ewk-definition |
| $a(u, v)$ | bir eliptik operatörün çift doğrusal formu, a(u, v) olarak | @sec:ewk-definition |
| $\ell$ | sınırlı bir doğrusal fonksiyonel, bir zayıf denklemin sağ tarafı | @sec:ewk-definition |
| $D(u, v)$ | u ve v'nin gradyanlarının çarpımının integrali, D(u, v) olarak | @sec:ewk-definition |
| $H^{-1}(U)$ | H_0^1(U)'nun dual uzayı, onun üzerindeki sınırlı doğrusal fonksiyoneller | @sec:ewk-dual |
| $\Sigma$ | Lu = mü u'nun 0'dan başka bir zayıf çözümü olan mü gerçek sayılarının kümesi | @sec:ewk-fredholm |
| $J(v)$ | v'nin, minimumu zayıf çözüm olan enerjisi, J(v) olarak | @sec:ewk-energy |
| $D^2 u$ | u'nun ikinci türevlerinin matrisi, D^2 u olarak | @sec:ewk-plate |
| $\mathcal{T}$ | bir çokgenin bir üçgenlemesi | @sec:ewk-fem |
| $V_\mathcal{T}$ | bir üçgenlemenin her üçgeni üzerinde doğrusal ve sınır üzerinde 0 olan sürekli fonksiyonlar | @sec:ewk-fem |
