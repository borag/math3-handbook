---
title: "Tam değerlerle hesap"
source: content/S19-trigonometry/02-special-angles/02-spa-exact.md
source_hash: "914c8ba4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\frac{\sqrt3}{2}$ bir tam değerdir, 0.8660 ise yuvarlanmış bir değerdir. Bu kısımda Kısım 1'deki tam değerlerle hesap yapacağız. İfadeleri sadeleştireceğiz, üçgenleri çözeceğiz ve formülleri deneyeceğiz.

## Tam değerler ve yaklaşık değerler

Tam sayılarla, kesirlerle, köklerle (Bölüm 6'dan sonra $\pi$ ile de) yazılmış, yuvarlanmamış bir sayıya **tam değer** denir. $\frac12$, $\sqrt3$ ve $\frac{\sqrt2}{2}$ sayıları tam değerlerdir. 0.8660 gibi bir ondalık gösterim, $\frac{\sqrt3}{2}$ sayısının yaklaşık değeridir: tam değerle dört basamağa kadar aynıdır ve hata 0.00005'ten küçüktür.

Tam değerler, S15'teki karekök kurallarına uyar. Örneğin $\left(\frac{\sqrt3}{2}\right)^2 = \frac{3}{4}$ tam olarak doğrudur, ama $0.8660^2 = 0.74995600$ sayısı $\frac34$ değildir. Yaklaşık değerlerle hesap yaparsak yuvarlama hataları büyür. Tam değerlerde böyle hatalar olmaz. Ondalık gösterim gerekiyorsa yalnızca bir kez, en sonda yuvarlarız.

::: example ex:spa-expressions (Üç ifade)
Tam değerleri bulun.

(a) $\sin 30^\circ \cos 60^\circ + \cos 30^\circ \sin 60^\circ = \frac12 \cdot \frac12 + \frac{\sqrt3}{2} \cdot \frac{\sqrt3}{2} = \frac14 + \frac34 = 1$.

(b) $\tan^2 60^\circ - 2 \sin^2 45^\circ = (\sqrt3)^2 - 2 \cdot \left(\frac{\sqrt2}{2}\right)^2 = 3 - 2 \cdot \frac24 = 2$.

(c) $\dfrac{\sin 60^\circ}{1 + \cos 60^\circ} = \dfrac{\sqrt3 / 2}{3/2} = \dfrac{\sqrt3}{3}$.

\(c) maddesinin cevabı $\tan 30^\circ$ değeridir. Bu, @exr:rtt-half-tangent ile verilen $\tan \frac{A}{2} = \frac{\sin A}{1 + \cos A}$ kuralının $A = 60^\circ$ için sonucudur.
:::

\(a) ve (c) maddelerinde olduğu gibi, cevaplar çoğu zaman sorulardan daha sadedir. (a) maddesinin neden 1 verdiğini Bölüm 9 açıklar.

## Paydayı rasyonel yapmak

$30^\circ$ açısının tanjantı $\frac{1}{\sqrt3}$ çıktı. S15'te olduğu gibi (@def:surd-rationalize), paydasında kök olmayan $\frac{\sqrt3}{3}$ biçimini tercih ederiz. İkisi aynı sayıdır, ama ikincisini karşılaştırmak ve toplamak daha kolaydır. Paydadaki $a + \sqrt b$ gibi bir toplamdan kurtulmak için pay ile paydayı $a - \sqrt b$ ile çarpın (@prop:surd-conjugate-product).

::: example ex:spa-rationalize (Toplam içinde bir kök)
$\dfrac{1}{1 + \tan 30^\circ}$ ifadesini paydası rasyonel olacak biçimde yazın.

Önce $1 + \tan 30^\circ = 1 + \frac{\sqrt3}{3} = \frac{3 + \sqrt3}{3}$. Böylece şunu buluruz:
$$ \frac{1}{1 + \tan 30^\circ} = \frac{3}{3 + \sqrt3} = \frac{3(3 - \sqrt3)}{(3 + \sqrt3)(3 - \sqrt3)} = \frac{3(3 - \sqrt3)}{9 - 3} = \frac{3 - \sqrt3}{2} . $$
Hesap makinesiyle kontrol edin: iki taraf da yaklaşık 0.6340 eder.
:::

## Üçgenleri tam olarak çözmek

Bir dik üçgenin açıları özel açılarsa kenarları tam değerlerdir. Bölüm 1'deki kurallar yine geçerlidir: dik kenarlar $c \sin A$ ve $c \cos A$'dır, karşı kenar da komşu kenarın $\tan A$ ile çarpımıdır.

::: example ex:spa-hypotenuse-ten (Hipotenüs 10 ve açı 60°)
Bir dik üçgenin hipotenüsü 10 ve bir açısı $60^\circ$'dir. $60^\circ$ açısının karşı kenarı $10 \sin 60^\circ = 5\sqrt3$, komşu kenarı $10 \cos 60^\circ = 5$'tir. Alan $\frac12 \cdot 5 \cdot 5\sqrt3 = \frac{25\sqrt3}{2}$ olur.
:::

::: example ex:spa-hexagon (Düzgün bir altıgen)
Bir düzgün altıgenin kenarı 2'dir. Karşılıklı iki kenar arasındaki uzaklığı ve alanı bulun.

Merkezden altı köşeye çizilen doğru parçaları altıgeni altı üçgene ayırır. Her üçgenin merkezdeki açısı $\frac{360^\circ}{6} = 60^\circ$'dir ve iki kenarı eşittir, bu yüzden diğer iki açısı da $60^\circ$'dir (@thm:cgr-base-angles ve @thm:pll-angle-sum). Demek ki altı üçgen de kenarı 2 olan eşkenar üçgendir. Her birinin yüksekliği $2 \sin 60^\circ = \sqrt3$'tür. Karşılıklı iki kenar arasındaki uzaklık bu yüksekliklerden ikisidir: $2\sqrt3$. Alan $6 \cdot \frac12 \cdot 2 \cdot \sqrt3 = 6\sqrt3 \approx 10.39$ olur.
:::

Sıradaki örnek, ikizkenar üçgeni yeni bir biçimde kullanır. Kısım 3 aynı fikri bir açının yarısını almak için kullanır.

::: example ex:spa-two-angles (İki açı, bir uzunluk)
$ABC$ üçgeninde dik açı $C$ köşesindedir ve $\angle A = 30^\circ$'dir. $CA$ dik kenarı üzerindeki bir $D$ noktası için $\angle BDC = 60^\circ$ ve $AD = 20$'dir. $BC$ uzunluğunu bulun.

$ADB$ açısı $180^\circ - 60^\circ = 120^\circ$'dir. $ABD$ üçgeninin açıları toplamı $180^\circ$ olduğundan $\angle ABD = 180^\circ - 30^\circ - 120^\circ = 30^\circ$ bulunur. $ABD$ üçgeninin iki açısı $30^\circ$'dir, bu yüzden $BD = AD = 20$ olur (@thm:iso-converse). $BCD$ dik üçgeninde $60^\circ$ açısının karşı kenarı $BC = 20 \sin 60^\circ = 10\sqrt3 \approx 17.32$'dir.
:::

Bölüm 3'te $A$ ve $D$ yerdeki iki noktadır, $B$ ise bir kulenin tepesidir. Örnek o zaman kulenin yüksekliğini ölçer.

## Bir formülü denemek

Tam değerler, bir formülü denemek için iyidir. Özel bir açıyı iki tarafa da koyun. İki taraf aynı değilse formül yanlıştır. Aynıysa formül doğru olabilir, ama tek bir açı onu ispatlamaz.

::: pitfall pit:spa-add (Oranlar toplanmaz)
$\sin(A + B) = \sin A + \sin B$ doğru mu? $A = B = 30^\circ$ deneyin. Sol taraf $\sin 60^\circ = \frac{\sqrt3}{2} \approx 0.866$, sağ taraf $\frac12 + \frac12 = 1$'dir. Demek ki kural yanlıştır. Aynı biçimde $\tan(30^\circ + 30^\circ) = \sqrt3$ ama $2 \tan 30^\circ = \frac{2\sqrt3}{3} \approx 1.155$'tir. $\sin(A + B)$ ve $\tan(A + B)$ için doğru kuralları Bölüm 9 verir.
:::

::: example ex:spa-test (Denemeyi geçen bir formül)
$\sin 2A = 2 \sin A \cos A$ formülünü $A = 30^\circ$ için deneyin. Sol taraf $\sin 60^\circ = \frac{\sqrt3}{2}$ olur. Sağ taraf $2 \cdot \frac12 \cdot \frac{\sqrt3}{2} = \frac{\sqrt3}{2}$ olur. İkisi aynıdır. Formül, Kısım 3'teki değerlerle $A = 15^\circ$ ve $A = 22.5^\circ$ için de denemeyi geçer. Bölüm 10 onu bütün açılar için ispatlar.
:::

::: check chk:spa-exact
1. $\sin^2 60^\circ + \cos^2 45^\circ - \tan 45^\circ$ ifadesinin tam değerini bulun.
2. $\dfrac{2}{\sqrt3 - 1}$ ifadesini paydası rasyonel olacak biçimde yazın.
3. Bir dik üçgenin hipotenüsü 8 ve bir açısı $45^\circ$'dir. Dik kenarlarını ve alanını tam olarak bulun.
4. $\cos 2A = 2 \cos A - 1$ formülünü $A = 30^\circ$ ile deneyin. Doğru mu?
:::
