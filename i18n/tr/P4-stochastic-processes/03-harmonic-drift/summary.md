---
title: "Özet"
source: content/P4-stochastic-processes/03-harmonic-drift/summary.md
source_hash: "5b6731e0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Tek sunucusu olan bir kuyruk $X_{n+1} = \max(X_n - 1, 0) + A_{n+1}$ ile hareket eder. Güçlü yasa yalnızca $\rho > 1$ yüküne karar verir (@eq:drift-queue, @eq:drift-queue-below).
- Ulaşma olasılıkları ve ortalama ulaşma zamanları, doğrusal sistemlerin negatif olmayan en küçük çözümleridir ve yalnızca eşitsizlikleri sağlayan bir fonksiyon bir üst sınırdır (@thm:drift-minimal-solution). Kesilmiş bir sistem bir alt sınır ve bir üst sınır verir (@eq:drift-truncation).
- Negatif olmayan bir üst harmonik fonksiyon yol boyunca bir üst martingal verir ve bu yakınsar. Demek ki indirgenemez bir zincir ancak ve ancak negatif olmayan üst harmonik fonksiyonları sabit ise kalıcıdır (@lem:drift-supermartingale, @thm:drift-recurrence-superharmonic). O zaman sınırlı harmonik fonksiyonları da sabittir (@prop:drift-liouville).
- Sonlu bir $F$ kümesinin dışında üst harmonik olan ve bir yerde $F$ üzerindekinden daha küçük olan sınırlı bir fonksiyon geçiciliği ispatlar. $0 < \alpha < d - 2$ olan $|x|^{-\alpha}$ fonksiyonu bunu $d \ge 3$ boyutta basit rastgele yürüyüş için yapar (@prop:drift-transience-criterion, @prop:drift-zd).
- Sonsuza ıraksayan ve sonlu bir kümenin dışında sürüklenmesi en çok $0$ olan bir fonksiyon kalıcılığı ispatlar. Uzaklarda yukarı adım olasılığı $\frac12 + \frac{c}{x}$ olan yürüyüş ancak ve ancak $c \le \frac14$ ise kalıcıdır (@prop:drift-recurrence-criterion, @prop:drift-birth-death).
- Sonlu bir $F$ kümesinin dışında en çok $-\varepsilon$ olan bir sürüklenme $\mathbb{E}_x[\tau_F] \le V(x)/\varepsilon$ ve indirgenemez bir zincir için pozitif kalıcılık verir. Pozitif kalıcı her zincirin böyle bir fonksiyonu vardır (@thm:drift-foster, @prop:drift-foster-converse).
- Kuyruk $\rho < 1$ için pozitif kalıcı, $\rho = 1$ için sıfır kalıcı, $\rho > 1$ için geçicidir. $\rho < 1$ için $x$'ten başlayınca ortalama $x/(1 - \rho)$ adım sonra boşalır (@cor:drift-queue).
- $PV \le V - g + s$ eşitsizliği $g$'nin durağan ortalamasını $s$'ninkiyle sınırlar; geometrik bir sürüklenme üstel kuyruk olasılıkları ve geometrik bir yakınsama hızı verir (@thm:drift-comparison, @eq:drift-exponential-moment, @prop:drift-geometric).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $A_n$ | $n$. adımdaki varışların sayısı | @sec:drift-opening |
| $\rho$ | kuyruğun yükü, bir adımdaki ortalama varış sayısı | @sec:drift-opening |
| $Pf$ | $f$'nin, zincirin bir adımından sonraki ortalaması | @sec:drift-harmonic |
| $c$ | bir adımın maliyeti, Kısım 3.5'te ise dışa doğru itmenin büyüklüğü | @sec:drift-harmonic |
| $\varphi$ | bir kümeye varışın maliyeti | @sec:drift-harmonic |
| $u$ | ortalama toplam maliyet, negatif olmayan minimal çözüm | @sec:drift-harmonic |
| $h$ | başlangıcın fonksiyonu olarak bir ulaşma olasılığı | @sec:drift-harmonic |
| $r$ | bir yürüyüşün $(1 - p)/p$ oranı | @sec:drift-harmonic |
| $h_N$ | $N$'de kesilmiş durum uzayında ulaşma olasılığı | @sec:drift-harmonic |
| $V$ | durumlar üzerinde negatif olmayan, üst harmonik ya da bir $F$ kümesinin dışında sürüklenmesi sınırlanmış bir fonksiyon | @sec:drift-superharmonic |
| $F$ | dışında bir sürüklenme koşulunun geçerli olduğu, ölçütlerde sonlu olan bir durum kümesi | @sec:drift-superharmonic |
| $\alpha$ | bir test fonksiyonunun üssü | @sec:drift-transience |
| $e_i$ | kafesin $i$. birim vektörü | @sec:drift-transience |
| $\varepsilon$ | negatif bir sürüklenmenin en küçük büyüklüğü | @sec:drift-foster |
| $g$ | durağan ortalaması sınırlanan fonksiyon | @sec:drift-comparison |
| $s$ | bir sürüklenme koşulunun sınırlı terimi | @sec:drift-comparison |
| $\lambda$ | geometrik bir sürüklenmenin çarpanı | @sec:drift-comparison |
