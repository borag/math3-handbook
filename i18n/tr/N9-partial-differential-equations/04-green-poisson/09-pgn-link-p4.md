---
title: "Bağlantı: Brown hareketi"
source: content/N9-partial-differential-equations/04-green-poisson/09-pgn-link-p4.md
source_hash: "451c04b3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, Dirichlet probleminin çözümünü rastgele yollar üzerinden bir ortalama olarak okur.

## Çıkış noktası {#sec:pgn-p4-link link=P4}

P3 doğru üzerinde Brown hareketini kurar, P4 onu $\mathbb{R}^n$'de inceler. Bir parçacık, sınırlı bir $U$ açık kümesinin bir $x$ noktasından başlar ve yeğlediği bir yön olmadan rastgele hareket eder. Yolu süreklidir ve $1$ olasılıkla er geç $U$'dan çıkar. $X$, $\partial U$'nun, parçacığın $U$'dan ilk çıktığı noktası olsun. $\partial U$ üzerinde sürekli bir $g$ fonksiyonu için şunu alın:
$$ u(x) = \mathbb{E}\big[ g(X) \big] \qquad \text{başlangıç noktası: } x . $$ {#eq:pgn-exit}

Bu fonksiyon harmoniktir. $\bar B(x, r) \subset U$ olsun. Parçacık dışarı çıkarken önce $\partial B(x, r)$ küresini geçer. Simetri gereğince geçiş noktası küre üzerinde eşit yayılmıştır. Hareket oradan yeniden başlar. Demek ki $u(x)$, $u(y)$ değerlerinin küre üzerindeki ortalamasıdır; bu da ortalama değer özelliğidir. İspat güçlü Markov özelliğini gerektirir ve [@morters2010, Bölüm 3] onu verir. Bu bağlantıyı Kakutani 1944'te buldu [@kakutani1944].

Bir $x_0$ düzenli sınır noktasında fonksiyon $g(x_0)$ değerini alır: $x_0$'ın yakınından başlayan bir parçacık $U$'dan, $1$'e yakın bir olasılıkla, $x_0$'ın yakınında çıkar. Delinmiş yuvarın merkezinde bu bozulur, çünkü $n \ge 2$ ile $\mathbb{R}^n$'de yol, başlangıcından başka verilen bir noktaya $0$ olasılıkla uğrar. Demek ki $g(0)$ değerinin hiçbir etkisi yoktur. Lebesgue dikeninin ucu buna benzer: ucun yakınındaki yol, ince dikeni küçük olmayan bir olasılıkla ıskalar.

Bir yuvar için @thm:pgn-dirichlet-ball şimdi, $K(x, y)$ Poisson çekirdeğinin $X$ çıkış noktasının $dS$'ye göre yoğunluğu olduğunu söyler. Açılıştaki problem için bunun anlamı şudur: eksen üzerinde $\frac12$ yüksekliğinden başlayan bir parçacık, birim yuvardan $0.8292$ olasılıkla kürenin üst yarısından çıkar. Green fonksiyonunun da bir anlamı vardır. Üreteci $\Delta$ olan hareket için $\int_A G(x, y) \, dy$ sayısı, parçacığın $U$'dan çıkmadan önce $A \subset U$'da geçirdiği ortalama süredir.

::: check chk:pgn-p4-link
1. Bir parçacık, $\mathbb{R}^3$'ün $1 < |x| < 2$ kabuğundaki $x$'ten başlıyor. İç küreye hangi olasılıkla önce ulaşır?
2. $u(x)$, üreteci $\Delta$ olan bir parçacığın $\mathbb{R}^3$'ün birim yuvarından çıkmasına kadar geçen ortalama süre olsun. $u$ hangi denklemi çözer ve $u(0)$ kaçtır?
:::
