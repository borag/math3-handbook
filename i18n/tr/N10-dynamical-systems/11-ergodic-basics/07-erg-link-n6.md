---
title: Ölçüler ve ergodik teoremler
source: content/N10-dynamical-systems/11-ergodic-basics/07-erg-link-n6.md
source_hash: "e4fd9a34"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Ölçüler ve ergodik teoremler {#sec:erg-measures link=N6}

N6, Bölüm 12'deki Riesz temsil teoremi, $J(1) = 1$ olan $C(X)$ üzerindeki her pozitif doğrusal fonksiyonel $J$'yi, $J(\varphi) = \int \varphi \, d\mu$ olacak biçimde bir Borel olasılık ölçüsü $\mu$'ya dönüştürür. Fonksiyonel, ancak ve ancak her Borel kümesi $B$ için $\mu(f^{-1} B) = \mu(B)$ ise değişmez integraldir ve bu durumda $f$, $\mu$'yu korur. Bu bölümdeki değişmez integraller, dönmeler ve ikiye katlama dönüşümü için Lebesgue ölçüsü, $L$ için @eq:erg-logistic-density eşitliğindeki $\rho$ yoğunluklu ölçü ve çevrimler üzerinde nokta kütleleri olur. Korunan bir ölçü $\mu$, $f^{-1} B = B$ olan her Borel kümesi $B$ için $\mu(B) = 0$ ya da $1$ ise ergodiktir. Tek türlü ergodik bir dönüşümün tek değişmez ölçüsü ergodiktir.

Birkhoff'un noktasal ergodik teoremi, $\varphi$'nin herhangi bir integrallenebilir fonksiyon olmasına izin verir. $f$, $\mu$'yu koruyorsa $A_n \varphi(x)$, $\mu$-hemen her $x$ için $\int \varphi^* \, d\mu = \int \varphi \, d\mu$ olan değişmez bir $\varphi^*$ fonksiyonuna yakınsar. $\mu$ ergodik ise hemen her yerde $\varphi^* = \int \varphi \, d\mu$ olur. Von Neumann'ın ortalama ergodik teoremi, $\varphi \in L^2(\mu)$ için ortalamaların $L^2(\mu)$ normunda, $\varphi$'nin değişmez fonksiyonlar üzerine ortogonal izdüşümüne yakınsadığını söyler. $L$ ve ikiye katlama dönüşümünün $\rho$ ve $1$ yoğunluklu ölçüleri ergodiktir ve yoğunluklar pozitiftir. Bu yüzden uzunluk anlamında hemen her başlangıç noktası, $L$ için @sec:erg-averages kısmındaki $\int \varphi \rho \, dx$ ortalamalarını, ikiye katlama dönüşümü için ise $\int_0^1 \varphi \, dx$ ortalamasını verir. $\varphi$ ikili bir aralığın gösterge fonksiyonu olduğunda bu, hemen her sayının $2$ tabanında normal olduğunu söyleyen Borel teoremidir.

Tekrarlamanın da bir ölçü biçimi vardır. Poincaré'nin tekrarlama teoremi şunu söyler: $f$, $\mu$'yu koruyorsa ve $\mu(B) > 0$ ise, $B$'nin hemen her noktası $B$'ye sonsuz kez geri döner. Ergodik $\mu$ için Kac lemması, $B$'nin noktaları üzerinden $B$'ye ortalama dönüş süresini $1/\mu(B)$ olarak verir. @sec:erg-recurrence kısmındaki Markov zinciri biçimi, kaydırma dönüşümünün bir Markov ölçüsüyle ele alındığı durumdur.

$(0, 1)$ aralığındaki $G(x) = 1/x - \lfloor 1/x \rfloor$ Gauss dönüşümü, T1'in ve @sec:rotn-link-t1 kısmının konusu olan sürekli kesirleri okur. $x = [0; a_1, a_2, \ldots]$ ise $a_1 = \lfloor 1/x \rfloor$ ve $G(x) = [0; a_2, a_3, \ldots]$ olur. Dönüşüm $1/k$ noktalarında sürekli değildir, bu yüzden önceki kısımlar uygulanmaz. Dönüşüm, Gauss'un bulduğu $1/((1 + x) \log 2)$ yoğunluklu ölçüyü korur. $[a, b]$ aralığının ters görüntüleri $[1/(k + b), 1/(k + a)]$ aralıklarıdır ve kütlelerinin toplamı $\log_2 \frac{1 + b}{1 + a}$ eder. Bu ölçü ergodiktir. O zaman Birkhoff teoremi, hemen her $x$ için $k$ basamağının sıklığını $\log_2\bigl(1 + 1/(k(k + 2))\bigr)$ olarak verir. Bu sıklık $k = 1$ için $\log_2 \frac43 = 0.4150$ olur. @fig:erg-gauss içindeki resim, yoğunluğu ve bu sıklığı $\pi - 3$ sayısının bir yörüngesi üzerinde kontrol eder.

::: figure fig:erg-gauss {fig=n10-erg-gauss panels=2 width=1.0}
(a)~$G(x) = 1/x - \lfloor 1/x \rfloor$ Gauss dönüşümü ve $k \le 12$ için $(\frac1{k+1}, \frac1k]$ üzerindeki kolları. (b)~$\pi - 3$ sayısının kayan noktalı bir yörüngesinin $10^6$ noktasının, $40$ aralıkta ve alanı $1$ olacak biçimde ölçeklenmiş histogramı ve üstünde $1/((1 + x) \log 2)$ yoğunluğu. Her sütun yoğunluktan en çok $\%3$ farklıdır ve $1$ basamağının sıklığı $0.4150$ değerinden en çok $0.003$ uzaktadır.
:::

Bu teoremlerin ispatları, bir ölçünün entropisi ve karıştırıcılık P3 ve N16'dadır.
