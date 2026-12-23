---
title: "Alıştırmalar"
source: content/C6-signal-processing/04-filters/exercises.md
source_hash: "78d6f0b0"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

::: exercise exr:fltr-read {level=1}
@fig:fltr-specification içindeki (b)'ye bakın.

1. Bantların $\omega_p$ ve $\omega_s$ uçlarını ve $\delta_p$ ve $\delta_s$ hatalarını okuyun. Desibel cinsinden zayıflamayı bulun.
2. İki bantta, bantların uçlarıyla birlikte, hatanın ekstrem noktalarını sayın. Bu, uygun bir ağırlık için 11 katsayılı en iyi filtre midir?
:::

::: exercise exr:fltr-one-two-one {level=1}
$(1, 2, 1)$ katsayılarının genliğini bulun. Bu filtre hangi tiptendir? $0$, $\frac\pi2$ ve $\pi$'deki kazancı hesaplayın. $\pi$'deki sıfırı tip mi zorunlu kılar?
:::

::: exercise exr:fltr-sixty-decibels {level=1}
Bir filtrenin zayıflaması 60 dB'dir. Durdurma bandındaki bir tonun büyüklüğünü hangi çarpanla, enerjisini hangi çarpanla azaltır? Hangi zayıflama bir tonu ellide birine zayıflatır?
:::

::: exercise exr:fltr-high-pass {level=2}
$h$, $M + 1$ katsayılı bir doğrusal fazlı filtre ve $g[n] = (-1)^n h[n]$ olsun.

1. $\hat g(\omega) = \hat h(\omega - \pi)$ olduğunu gösterin.
2. $h$, bir alçak geçiren filtrenin @eq:fltr-specification belirtimini karşılasın. $g$'nin bantları nelerdir?
3. $h$ I. tiptense $g$ hangi tiptendir, $h$ II. tiptense hangi tiptendir? @prop:fltr-four-types önermesindeki zorunlu sıfırlarla karşılaştırın.
:::

::: exercise exr:fltr-type-two {level=2}
@prop:fltr-four-types önermesinin (b) maddesini ispatlayın.
:::

::: exercise exr:fltr-window {level=2}
@prop:fltr-window önermesini ispatlayın. $w$'nin sonlu olduğunu nerede kullanırsınız?
:::

::: exercise exr:fltr-kaiser-eighty {level=2}
Kaiser kuralını 80 dB'lik bir zayıflama ve genişliği $0.05\pi$ olan bir geçiş bandı için kullanın. Kural kaç katsayı verir ve I. tip için kaç katsayı gerekir? Bir saniyede 8000 örnekle I. tipten filtrenin çıktısı ne kadar gecikir?
:::

::: exercise exr:fltr-two-taps {level=2}
$x$ sinyalinin kovaryansı $0.9^{\lvert k \rvert}$'dir ve kayıt, varyansı $1$ olan beyaz gürültüyle $y = x + w$'dir. Katsayıları $h[0]$ ve $h[1]$ olan Wiener filtresini ve hatasını bulun. Hatayı, tek katsayılı en iyi filtreninkiyle karşılaştırın.
:::

::: exercise exr:fltr-predict {level=2}
$x$ ve $y$, @exr:fltr-two-taps alıştırmasındaki gibi olsun.

1. Gürültüsüz olarak, $x[n+2]$'yi $x[n], x[n-1], \dots, x[n-L+1]$'den öngörün. En iyi katsayıları ve hatayı bulun.
2. Şimdi yalnızca $y$ biliniyor. $x[n+1]$'in $y[n], \dots, y[n-L+1]$'den en iyi öngörüsünün, $x[n]$'nin aynı sayılardan en iyi kestiriminin $0.9$ katı olduğunu gösterin.
3. $e$, $x[n]$'nin en iyi kestiriminin hatası olsun. Öngörünün hatasının $0.19 + 0.81\, e$ olduğunu gösterin. Onu $L = 2$ için hesaplayın.
:::

::: exercise exr:fltr-two-intervals {level=2}
$W = 1$ ile $[0, \frac\pi4]$ ve $[\frac{3\pi}{4}, \pi]$ bantları için üç katsayılı en iyi filtreyi bulun. Hatasını verin ve en iyisi olduğunu @thm:fltr-alternation ile ispatlayın. Onu kesilmiş ideal filtreyle karşılaştırın.
:::

::: exercise exr:fltr-least-squares {level=3}
@prop:fltr-least-squares önermesini ispatlayın.

1. $J(a) = a^{\mathsf T} Q a - 2 b^{\mathsf T} a + \int_0^\pi W D^2\, d\omega$ olduğunu gösterin.
2. $a \ne 0$ için $a^{\mathsf T} Q a > 0$ olduğunu gösterin. Tek bir noktada $W \ne 0$ olması neden yetmez?
3. Kareye tamamlayın ve ispatı bitirin.
:::

::: exercise exr:fltr-lower-bound {level=3}
@prop:fltr-lower-bound önermesini ispatlayın. Derecesi en çok $r - 1$ olan bir $q$ polinomunun en büyük hatasının $\min_i \lvert e(x_i) \rvert$'den küçük olduğunu varsayın. $q - p$'nin sıfırlarını sayın.
:::

::: exercise exr:fltr-wiener-infinite {level=3}
@prop:fltr-wiener-infinite önermesini ispatlayın.

1. $h \in \ell^1$ ile $u = (\delta - h) * x$ ve $v = h * w$ olsun. $\mathbb{E}\, \lvert u[n] - v[n] \rvert^2 = c_u[0] + c_v[0]$ olduğunu gösterin ve bu sayıyı frekanslar üzerinden bir integral olarak yazın.
2. @eq:fltr-complete-square eşitliğini ispatlayın.
3. $\frac{S_x}{S_x + S_w}$'nin $\ell^1$'deki bir dizinin dönüşümü olduğunu @thm:gelf-wiener ile gösterin. Biriciklikle birlikte ispatı bitirin.
:::

::: exercise exr:fltr-step-bound {level=3}
İki katsayılı öğrenen bir filtrenin, kovaryansı $0.9^{\lvert k \rvert}$ olan bir girdisi vardır. @prop:fltr-lms-mean önermesinin varsayımlarının geçerli olduğunu varsayın.

1. $R$'yi, özdeğerlerini ve özvektörlerini ve $\mu$ adımı için sınırı bulun.
2. Yönünü bilmiyorsanız, ortalama hatayı en hızlı küçülten adım hangisidir? $\frac{1}{1000}$ çarpanı için kaç adım gerekir?
3. Varyansı $1$ olan beyaz gürültü, en iyi adımla, kaç adım gerektirirdi?
:::

::: exercise exr:fltr-parks-mcclellan {level=4 source=parksmcclellan1972}
Parks ve McClellan'ın yöntemi üzerine bir rapor yazın. Kaynağın, bir filtrenin tasarımını bir yaklaşım problemine nasıl çevirdiğini ve bir sonraki referansı nasıl bulduğunu açıklayın. Bunu @alg:fltr-exchange algoritmasının 4 ve 5. adımlarıyla karşılaştırın. Sonra II. tipten filtreler için bir program yazın: istenen yanıtı $\cos \frac\omega2$'ye bölün ve ağırlığı değiştirin. Onu 74 katsayı ve @ex:fltr-kaiser örneğindeki bantlarla test edin.
:::

::: exercise exr:fltr-lms-square {level=4 source=widrowhoff1960}
@eq:fltr-lms-square içindeki girdi ve gürültü için, öğrenen bir filtrenin çok sayıda adımdan sonraki hatasını inceliyoruz.

1. $\mathbb{E}\, e[n]^2 = \sigma^2 + \mathbb{E}\, \lVert u_n \rVert^2$ olduğunu gösterin ve $0 < \mu < \frac{2}{L+2}$ için limitini bulun. $\mu$ küçükken $\sigma^2$'nin hangi kesri eklenir?
2. Şimdi girdi vektörleri, genel bir pozitif tanımlı $R$ ile, bağımsız olsun. Küçük $\mu$ için $C = \lim \mathbb{E}\, [u_n u_n^{\mathsf T}]$ matrisi, $RC + CR = \mu \sigma^2 R$'nin bir çözümüne yakındır. Nedenini açıklayın, bu denklemi çözün ve eklenen $\operatorname{tr} RC$ hatasını bulun.
3. Sonucu bir programla, önce bağımsız vektörlerle, sonra tek bir sinyalin ardışık pencereleriyle test edin.
4. Makinenin ağırlıklarının nasıl uyarlandığını kaynakta okuyun ve kuralını @eq:fltr-lms ile karşılaştırın.
:::

::: exercise exr:fltr-exchange-run {level=2 compute=true}
@alg:fltr-exchange için bir program yazın. $W = 1$ ile, $0.45\pi$'ye kadar geçirme bandı ve $0.55\pi$'den başlayan durdurma bandı için 33, 63 ve 67 katsayılı filtreler tasarlayın. Zayıflamayı, hatanın dönüşümlü işaretli ekstremumlarının sayısını ve adım sayısını yazdırın. Her ikinci katsayı hakkında ne fark ediyorsunuz?
:::

::: exercise exr:fltr-lean {level=2 lean=true}
$y[n] = x[n] + a\, y[n-1]$ filtresinin katsayıları $n \ge 0$ için $a^n$'dir. $\omega = 0$'daki yanıtı bunların toplamıdır. $\lvert x \rvert < 1$ olan bir $x$ gerçek sayısı için $\sum_n x^n$ serisinin yakınsadığını ve toplamının $\frac{1}{1 - x}$ olduğunu Lean'de ifade edin ve ispatlayın.
:::

::: lean exr:fltr-lean
:::

## Konuşalım

- Hiçbir filtrenin 100 Hz'in altındaki bütün tonları giderip üstündeki bütün tonları tutmamasının nedenini bir arkadaşınıza açıklayın. Zayıflaması 40 dB olan bir filtre bunun yerine ne yapar?
- Almaşma teoremini, yalnızca doğruları bilen bir sınıfa öğretiyorsunuz. İki aralık üzerindeki en iyi sabitle ve en iyi doğruyla, almaşması gereğinden az olan bir hatanın neden küçültülebildiğini gösterin.
- Proje: sesinizi bir vantilatörün ya da bir elektrik kablosunun yanında kaydedin. Spektruma bakın, bir belirtim yazın ve yapabildiğiniz en kısa filtreyi tasarlayın. Sonucu dinleyin.
