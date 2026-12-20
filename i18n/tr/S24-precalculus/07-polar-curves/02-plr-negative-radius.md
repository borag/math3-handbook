---
title: "Bir nokta için pek çok ad"
source: content/S24-precalculus/07-polar-curves/02-plr-negative-radius.md
source_hash: "10017a8a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Kartezyen koordinatlarda her noktanın tek bir $(x, y)$ ikilisi vardır. Kutupsal koordinatlarda bu durum geçerli değildir. $\frac{\pi}{9}$ açısıyla 5 km uzakta olan bir gemi, $\frac{\pi}{9} + 2\pi$ açısıyla da 5 km uzaktadır, çünkü radar ışınının tam bir dönüşü onu aynı ışına geri getirir. Bu kısım bir noktanın bütün kutupsal adlarını sıralar ve negatif bir $r$ değerine izin verir.

## Tam dönüşler

@def:plr-coordinates uyarınca $\theta$ açısı, bitim kenarı $OP$ ışını olan herhangi bir açı olabilir. $2\pi$ eklemek ışını değiştirmez. Bu yüzden her $k$ tam sayısı için $(r, \theta)$ ve $(r, \theta + 2\pi k)$ aynı noktanın adıdır. Kutup noktası uç durumdur: her $\theta$ için $(0, \theta)$ ona ad olur.

## Negatif yarıçap

$r$ negatif de olabilirse kutupsal denklemler daha sade olur. Fikir şudur: $\theta$ yönüne dönün ve $|r|$ uzaklığı kadar geriye yürüyün.

::: definition def:plr-negative (Negatif yarıçap)
$r < 0$ için $(r, \theta)$ ikilisi, kutupsal koordinatları $(|r|, \theta + \pi)$ olan noktanın adıdır. Bu nokta $O$'dan $|r|$ uzaklıktadır ve $\theta$ açısındaki ışının karşısındaki ışın üzerindedir.
:::

@prop:plr-convert önermesindeki dönüşüm formülleri hâlâ geçerlidir. $r < 0$ için nokta şudur:
$$ \big(|r|\cos(\theta + \pi),\ |r|\sin(\theta + \pi)\big) = \big(-|r|\cos\theta,\ -|r|\sin\theta\big) = (r\cos\theta,\ r\sin\theta). $$
Bundan sonra her $(r, \theta)$ gerçek sayı ikilisi $(r\cos\theta, r\sin\theta)$ noktasına ad olur ve bu noktanın $O$'ya uzaklığı $|r|$'dir.

::: pitfall pit:plr-negative-direction (Negatif yarıçap ters yönü gösterir)
$\left(-2, \frac{\pi}{3}\right)$ adlı nokta $\frac{\pi}{3}$ yönünde değildir. Karşı yön olan $\frac{4\pi}{3}$ yönündedir ve üçüncü bölgededir: $\left(-2\cos\frac{\pi}{3}, -2\sin\frac{\pi}{3}\right) = (-1, -\sqrt{3})$.
:::

Şimdi bir noktanın bütün adlarını sıralayabiliriz.

::: proposition prop:plr-names (Bir noktanın bütün adları)
$P \neq O$ noktasının adı $(r, \theta)$ olsun. $P$'ye ad olan ikililer tam olarak şunlardır:
$$ (r,\ \theta + 2\pi k) \quad\text{ve}\quad (-r,\ \theta + \pi + 2\pi k), \qquad k \text{ bir tam sayı}. $$
:::

::: proof
İki türdeki ikililer de $P$'nin adıdır: birincisi $\cos$ ve $\sin$, $2\pi$ sonra tekrar ettiği için, ikincisi $-r\cos(\theta + \pi) = r\cos\theta$ ve $-r\sin(\theta + \pi) = r\sin\theta$ olduğu için.

Tersine, $(s, \varphi)$ ikilisi $P$'nin adı olsun. $O$'ya uzaklıktan $|s| = |r|$ bulunur, yani $s = r$ ya da $s = -r$ olur ve $s \neq 0$'dır. $s = r$ ise $r\cos\varphi = r\cos\theta$ ve $r\sin\varphi = r\sin\theta$ olur. $r$'ye bölün: $\varphi$ ve $\theta$ açılarının kosinüsleri ve sinüsleri aynıdır. @sec:argument kısmında gördüğümüz gibi bu açılar tam sayıda tam dönüş kadar farklıdır, yani $\varphi = \theta + 2\pi k$ olur. $s = -r$ ise $\cos\varphi = -\cos\theta = \cos(\theta + \pi)$ olur ve aynısı sinüs için de geçerlidir, yani $\varphi = \theta + \pi + 2\pi k$ olur.
:::

::: example ex:plr-names (Dört ad)
$P = (1, \sqrt{3})$ noktasında $r = 2$ ve $\theta = \frac{\pi}{3}$ olur. $-2\pi \le \theta < 2\pi$ olan adları şunlardır:
$$ \left(2, \tfrac{\pi}{3}\right), \quad \left(2, -\tfrac{5\pi}{3}\right), \quad \left(-2, \tfrac{4\pi}{3}\right), \quad \left(-2, -\tfrac{2\pi}{3}\right). $$
@fig:plr-names, $r = -2$ olan adların $P$'ye nasıl ulaştığını gösteriyor: $\frac{4\pi}{3}$ açısındaki ışının yönüne dönün ve $O$'dan geçerek geriye yürüyün.
:::

::: figure fig:plr-names {fig=s24-plr-names width=0.4}
$P = (1, \sqrt{3})$ noktası ve iki adı. $\left(2, \frac{\pi}{3}\right)$ adı, $\frac{\pi}{3}$ açısındaki ışın boyunca 2 birim ileri yürür. $\left(-2, \frac{4\pi}{3}\right)$ adı, $\frac{4\pi}{3}$ açısındaki kesikli ışının yönüne döner ve $O$'dan geçerek 2 birim geriye yürüyüp aynı $P$ noktasına ulaşır.
:::

## $r$ ve $\theta$ cinsinden denklemler

$x = r\cos\theta$, $y = r\sin\theta$ ve $x^2 + y^2 = r^2$ eşitlikleri bir noktanın her adı için geçerli olduğundan, $x$ ve $y$ cinsinden bir denklem $r$ ve $\theta$ cinsinden yazılabilir, tersi de olur. Bir noktanın çok adı olduğu için, $r$ ve $\theta$ cinsinden bir denklemi okumak için bir kurala ihtiyacımız var. Kural şudur: bir nokta, adlarından en az biri denklemi sağlıyorsa o denklemi sağlar.

Örneğin $r = 3$ denklemi, $O$ merkezli ve yarıçapı 3 olan çemberi anlatır. $(-3, 0)$ noktasının $(-3, 0)$ adı $r = 3$ denklemini sağlamaz ama $(3, \pi)$ adı sağlar. Yani $(-3, 0)$ olması gerektiği gibi çemberin üzerindedir. $r = -3$ denklemi de aynı çemberi anlatır, çünkü $(r, \theta)$ ikilisi ancak ve ancak $(-r, \theta + \pi)$ ikilisi $r = -3$ denklemini sağlıyorsa $r = 3$ denklemini sağlar.

$\theta = \frac{\pi}{4}$ denklemi, $r$ herhangi bir gerçek sayı olmak üzere bütün $\left(r, \frac{\pi}{4}\right)$ noktalarını anlatır. $r$ negatif olabildiğinde bu yalnızca bir ışın değildir: $O$'dan geçen $y = x$ doğrusunun tamamıdır.

::: proposition prop:plr-circle-pole (Kutup noktasından geçen çember)
$a \neq 0$ olsun. Merkezi $(a, 0)$ ve yarıçapı $|a|$ olan çember şu denklemle anlatılır:
$$ r = 2a\cos\theta. $$
Aynı biçimde $b \neq 0$ olmak üzere $r = 2b\sin\theta$, merkezi $(0, b)$ ve yarıçapı $|b|$ olan çemberi anlatır.
:::

::: proof
$(x, y)$ noktası, $(x - a)^2 + y^2 = a^2$ olduğunda, yani $x^2 + y^2 = 2ax$ olduğunda çemberin üzerindedir. Noktanın herhangi bir $(r, \theta)$ adı için bu, $r^2 = 2ar\cos\theta$ ya da $r(r - 2a\cos\theta) = 0$ biçimini alır.

$P \neq O$ noktası çemberin üzerindeyse onun her adında $r \neq 0$ olur, bu yüzden her ad $r = 2a\cos\theta$ denklemini sağlar. Kutup noktası çemberin üzerindedir ve onun $\left(0, \frac{\pi}{2}\right)$ adı $r = 2a\cos\theta$ denklemini sağlar. Tersine, bir noktanın bir adı $r = 2a\cos\theta$ denklemini sağlıyorsa $r^2 = 2ar\cos\theta$ denklemini de sağlar, yani nokta çemberin üzerindedir. İkinci ifadenin ispatı, $x$ yerine $y$ alınarak aynıdır.
:::

::: check chk:plr-names
1. $\left(3, \frac{\pi}{4}\right)$ noktasının iki adını daha verin, bunlardan biri negatif $r$ ile olsun.
2. $\left(-4, \frac{\pi}{2}\right)$ adlı noktanın Kartezyen koordinatlarını bulun.
3. $x^2 + y^2 = 6y$ denklemini kutupsal biçimde yazın ve hangi eğri olduğunu söyleyin.
4. $P$ noktasının adı $(-2, 0)$'dır. $P$, $r = 2$ eğrisinin üzerinde midir? $\theta = 0$ eğrisinin üzerinde midir?
:::
