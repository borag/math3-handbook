---
title: "Özdeşlikleri kullanmak"
source: content/S19-trigonometry/08-identities/04-idn-simplify.md
source_hash: "f50fa74b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Özdeşlikler birer araçtır. Onlarla bir ifadeyi daha kısa yazabilir, bir fonksiyonun en büyük ve en küçük değerlerini bulabiliriz. Ayrıca bir parametreyle verilen bir eğri tanımını $x$ ve $y$ cinsinden bir denkleme dönüştürürler. Bu kısımda bunların her birini yapacağız.

## Sadeleştirmek

Bir ifadeyi sadeleştirmek için onu mümkün olduğunca az trigonometrik fonksiyonla yazın ve bildiğimiz özdeşlikleri kullanın. @prop:rad-symmetry önermesindeki kurallar, fonksiyonların içinden $-x$, $\pi - x$, $\frac{\pi}{2} - x$ gibi sayıları kaldırır.

::: example ex:idn-simplify (Üç sadeleştirme)
(a) $\cos x \ne 0$ için: $\dfrac{1 - \sin^2 x}{\cos x} = \dfrac{\cos^2 x}{\cos x} = \cos x$.

(b) Her $x$ için: $\sin(\pi - x)\sin x + \cos(-x)\cos(2\pi - x) = \sin x \cdot \sin x + \cos x \cdot \cos x = 1$. Burada $\sin(\pi - x) = \sin x$, $\cos(-x) = \cos x$ ve $\cos(2\pi - x) = \cos(-x) = \cos x$ olur.

(c) $\cos x \ne 0$ için: $\cos^2 x\,(1 + \tan^2 x) = \cos^2 x \cdot \dfrac{1}{\cos^2 x} = 1$. Bu, @eq:idn-tangent eşitliğinden çıkar.
:::

## Bir fonksiyonun görüntü kümesi

::: proposition prop:idn-fourth (Dördüncü kuvvetlerin toplamı)
Her $x$ için şu eşitlik geçerlidir:
$$ \sin^4 x + \cos^4 x = 1 - 2\sin^2 x\cos^2 x , $$
ve $\sin^4 x + \cos^4 x$ değerleri $\frac12$ ile 1 arasındadır. $\frac12$ değerine $x = \frac{\pi}{4}$ noktasında, 1 değerine $x = 0$ noktasında ulaşılır.
:::

::: proof
Pisagor özdeşliğinin karesini alın:
$$ 1 = (\sin^2 x + \cos^2 x)^2 = \sin^4 x + 2\sin^2 x\cos^2 x + \cos^4 x . $$
Bu, formülü verir. Şimdi $s = \sin^2 x$ olsun. O zaman $\cos^2 x = 1 - s$ ve $0 \le s \le 1$ olur. Buradan $\sin^2 x\cos^2 x = s(1 - s)$ bulunur. Bu negatif değildir. Ayrıca şu eşitlik geçerlidir:
$$ \frac14 - s(1 - s) = s^2 - s + \frac14 = \left(s - \frac12\right)^2 \ge 0 . $$
Yani $0 \le \sin^2 x\cos^2 x \le \frac14$ ve $\frac12 \le 1 - 2\sin^2 x\cos^2 x \le 1$ olur. $x = \frac{\pi}{4}$ için $s = \frac12$ ve değer $\frac12$'dir. $x = 0$ için $s = 0$ ve değer 1'dir.
:::

@fig:idn-fourth içindeki resim grafiği gösteriyor. Bu grafik, $\frac12$ ile 1 arasında, periyodu $\frac{\pi}{2}$ olan bir dalgadır. Bölüm 10'daki formüllerle bu grafik $\frac34 + \frac14\cos 4x$ sinüzoidine dönüşür.

::: figure fig:idn-fourth {fig=s19-idn-fourth width=0.75}
$y = \sin^4 x + \cos^4 x$ grafiği. Kesikli $y = \frac12$ ve $y = 1$ doğruları arasında kalır.
:::

## Bir parametreyi yok etmek

Düzlemde hareket eden bir nokta, $t$ zamanının iki fonksiyonuyla tanımlanabilir: $x = f(t)$ ve $y = g(t)$. $t$ değişkeni bir parametredir. Çoğu zaman bir özdeşlik $t$'yi yok eder ve yol için $x$ ile $y$ cinsinden tek bir denklem verir.

::: example ex:idn-ellipse (Oval bir yol)
Bir nokta, $t$ anında $(3\cos t, 2\sin t)$ noktasında olacak biçimde hareket ediyor. Yolunun denklemini bulun.

$\frac{x}{3} = \cos t$ ve $\frac{y}{2} = \sin t$ olur. @eq:idn-pythagorean uyarınca şu eşitlik geçerlidir:
$$ \frac{x^2}{9} + \frac{y^2}{4} = \cos^2 t + \sin^2 t = 1 . $$
Tersine, $(x, y)$ bu denklemi sağlasın. O zaman $\left(\frac{x}{3}\right)^2 + \left(\frac{y}{2}\right)^2 = 1$ olur ve @prop:idn-converse önermesi $\frac{x}{3} = \cos t$ ve $\frac{y}{2} = \sin t$ olan bir $t$ verir. Yani yol, $\frac{x^2}{9} + \frac{y^2}{4} = 1$ eşitliğini sağlayan noktaların kümesidir; ne eksik ne fazla. @fig:idn-ellipse içindeki gibi, bu eğri, birim çemberin $x$ ekseni doğrultusunda 3 katına, $y$ ekseni doğrultusunda 2 katına uzatılmış hâlidir. Bu eğri bir elipstir. Konik kesitlerin incelenmesinde onunla yeniden karşılaşacaksınız.
:::

::: figure fig:idn-ellipse {fig=s19-idn-ellipse width=0.55}
$(3\cos t, 2\sin t)$ noktasının yolu ve içindeki birim çember.
:::

## İlk denklem

Özdeşlikler, iki fonksiyonlu bir denklemi tek fonksiyonlu bir denkleme de dönüştürür. Bölüm 12 trigonometrik denklemleri genel olarak inceler. İşte bir örnek.

::: example ex:idn-equation (İki fonksiyon yerine tek fonksiyon)
$0 \le x < 2\pi$ olmak üzere $2\sin^2 x + \cos x = 1$ denklemini sağlayan bütün $x$ değerlerini bulun.

$\sin^2 x$ yerine $1 - \cos^2 x$ yazın: $2 - 2\cos^2 x + \cos x = 1$, yani $2\cos^2 x - \cos x - 1 = 0$. $c = \cos x$ ile bu $(2c + 1)(c - 1) = 0$ olur, dolayısıyla $\cos x = 1$ ya da $\cos x = -\frac12$ bulunur. $[0, 2\pi)$ aralığında, @prop:wav-zeros uyarınca $\cos x = 1$ yalnızca $x = 0$ için olur. Kosinüs, birinci koordinatı $-\frac12$ olan çemberin iki noktasında $-\frac12$ değerini alır: $x = \frac{2\pi}{3}$ ve $x = \frac{4\pi}{3}$. Yani çözümler 0, $\frac{2\pi}{3}$ ve $\frac{4\pi}{3}$'dir.
:::

::: check chk:idn-simplify
1. $\cos x \ne 1$ için $\dfrac{\sin^2 x}{1 - \cos x}$ ifadesini sadeleştirin.
2. $\cos\left(\frac{\pi}{2} - x\right)\sin x - \cos(\pi - x)\cos x$ ifadesini sadeleştirin.
3. Bir nokta $t$ anında $(\cos t, 5\sin t)$ noktasındadır. Yolunun denklemini bulun.
:::
