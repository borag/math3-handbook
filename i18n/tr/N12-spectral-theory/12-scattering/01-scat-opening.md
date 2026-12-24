---
title: "Bir paket bir kuyuya çarpıyor"
source: content/N12-spectral-theory/12-scattering/01-scat-opening.md
source_hash: "98416619"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$V(x) = -\operatorname{sech}^2 x$ ile $L^2(\mathbb{R})$ üzerinde $H = -\frac{d^2}{dx^2} + V$ olsun ve $\psi_0$, kuyunun çok solunda, ortalama dalga sayısı $k_0 = 0.4$ olan bir Gauss paketi olmak üzere $\psi(t) = e^{-itH} \psi_0$ olsun. @fig:scat-opening ne olduğunu gösteriyor. Paket, serbest bir paketin yaptığı gibi $2 k_0$ hızıyla sağa hareket eder, $t = 60$ dolayında kuyuya çarpar ve bölünür. Bir parça sağa doğru yoluna devam eder, öteki geri döner ve ikisi de serbest paketler gibi yayılır.

İki kez türev almanın gösterdiği gibi, kuyunun $\lambda = \frac{\sqrt 5 - 1}{2}$ ile $\psi_b = c \operatorname{sech}^\lambda x$ bağlı durumu vardır ve enerjisi $-\lambda^2 = -0.382$'dir. $\psi(t)$'nin $\psi_b$ boyunca olan kısmı $e^{0.382 i t} \langle \psi_b, \psi_0 \rangle \psi_b$'dir ve hiçbir zaman ayrılmaz; burada $\psi_0$ çok uzakta başladığından $|\langle \psi_b, \psi_0 \rangle|^2 = 3 \cdot 10^{-9}$'dur. Geri kalanı, RAGE teoreminin öngördüğü gibi (@thm:ston-rage), her sınırlı bölgeyi terk eder.

Bunu iki soru izler. Birincisi, şu koşulu sağlayan bir $\varphi_+$ serbest durumu var mıdır:
$$ \lVert e^{-itH} \psi_0 - e^{-itH_0} \varphi_+ \rVert \to 0 \qquad (t \to \infty) , $$ {#eq:scat-asymptotic}
ve $\psi_0$'a nasıl bağlıdır? Bu bizi dalga operatörlerine (@sec:scat-wave-operators) ve onların varlığı için Cook yöntemine (@sec:scat-cook) götürür. İkincisi, kuyudan ayrılan her durum bu türden midir? Bu, asimptotik tamlıktır (@sec:scat-completeness). Bir durumun serbest geçmişinden serbest geleceğine dönüşüm saçılma operatörüdür (@sec:scat-scattering-operator).

Bir boyutta $k^2$ enerjisindeki serbest hareket, bir $e^{\pm ikx}$ düzlem dalga çiftidir ve potansiyel onları yalnızca karıştırır. İki sayı, yani $t(k)$ iletim ve $r(k)$ yansıma katsayıları, ne kadarının geçtiğini ve ne kadarının döndüğünü söyler (@sec:scat-one-dimension). Onlarla iletilen kütle $\int |\hat\psi_0|^2 |t|^2$'dir; bu, @fig:scat-opening içindeki paketin yaklaştığı $0.738$ değerini öngörür (@sec:scat-computing). Karmaşık düzlemdeki kutupları, bağlı durumlar ve rezonanslardır (@sec:scat-resonances).

::: check chk:scat-opening
1. $\lambda(\lambda + 1) = 1$ olduğunda $\operatorname{sech}^\lambda x$'in $-u'' - \operatorname{sech}^2 x \, u = -\lambda^2 u$ denklemini çözdüğünü kontrol edin.
2. $t = 120$'de kuyunun sağındaki kütle $0.7365$'tir, @ex:scat-packet ise $0.7376$ öngörür. Neden farklıdırlar?
:::
