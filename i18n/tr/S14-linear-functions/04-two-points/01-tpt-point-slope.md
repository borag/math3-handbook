---
title: Bir nokta ve eğim
source: content/S14-linear-functions/04-two-points/01-tpt-point-slope.md
source_hash: "457a70df"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Tekerlekli sandalyeler için yapılan bir rampa, bir kapı basamağında başlar. Birimi 1 m olan bir planda rampanın üst ucu $(2, 1)$ noktasındadır ve rampa sokağa doğru $-\tfrac{1}{12}$ eğimle iner. Bir usta, rampanın her yerdeki yüksekliğini bulabilmek için rampanın doğrusunun denklemini istiyor. Doğrunun bir noktasını ve eğimini biliyor, ama doğrunun düşey ekseni nerede kestiğini bilmiyor. Bu kısımda bir noktadan ve eğimden bir doğrunun denklemini yazacağız.

## Bölüm 2'deki testten denklem

$(2, 1)$ noktasından geçen ve eğimi $\tfrac{3}{2}$ olan $L$ doğrusunu alın. @fig:tpt-point-slope bu doğruyu gösteriyor. Hangi $(x, y)$ noktaları $L$ üzerindedir?

::: figure fig:tpt-point-slope {fig=s14-tpt-point-slope width=0.6}
$(2, 1)$ noktasından geçen ve eğimi $\tfrac{3}{2}$ olan doğru. $(2, 1)$ noktasından doğrunun bir $(x, y)$ noktasına yatay değişim $x - 2$, düşey değişim $y - 1$'dir. Bunların bölümü her zaman $\tfrac{3}{2}$'tür.
:::

Bölüm 2 bir test vermişti. $x \neq 2$ olan bir $(x, y)$ noktası, ancak ve ancak $(2, 1)$ noktasından $(x, y)$ noktasına eğim $\tfrac{3}{2}$ ise $L$ üzerindedir:
$$\frac{y - 1}{x - 2} = \frac{3}{2}.$$
İki tarafı 0 olmayan $x - 2$ ile çarparız ve şunu buluruz:
$$y - 1 = \tfrac{3}{2}(x - 2).$$
$(2, 1)$ noktasının kendisi de bu denklemi sağlar, çünkü $1 - 1 = 0$ ve $\tfrac{3}{2} \times (2 - 2) = 0$. Yani bu tek denklem bütün doğruyu anlatır. İçindeki sayılar, $\tfrac{3}{2}$ eğimi ve $(2, 1)$ noktasının iki koordinatıdır. Bu, sıradaki tanımın biçimini verir.

::: definition def:tpt-point-slope (Nokta-eğim biçimi) {lean="none: the school name for the equation y minus y1 equals m times x minus x1 of the line through one point with the slope m"}
$m$, $x_1$ ve $y_1$ birer sayı olsun.
$$y - y_1 = m(x - x_1)$$
denklemi **nokta-eğim biçimi**ndedir. Bu denklem $(x_1, y_1)$ noktasına ve $m$ eğimine aittir.
:::

$x$ ve $y$ harflerinin altındaki küçük 1 sayıları adın parçasıdır. $x_1$ ve $y_1$ harfleri, bilinen bir noktanın koordinatları olan iki sabit sayıdır. Küçük sayısı olmayan $x$ ve $y$ harfleri ise herhangi bir noktanın koordinatlarının yerine geçer. Bu biçimde yazılmış bazı denklemler:

1. $y - 5 = 2(x - 3)$ denklemi $(3, 5)$ noktasına ve 2 eğimine aittir.
2. $y - 1 = -4(x - 6)$ denklemi $(6, 1)$ noktasına ve $-4$ eğimine aittir.
3. $y + 2 = \tfrac{1}{3}(x - 9)$ denklemi $(9, -2)$ noktasına ve $\tfrac{1}{3}$ eğimine aittir, çünkü $y + 2 = y - (-2)$.
4. $y - 7 = 5(x + 1)$ denklemi $(-1, 7)$ noktasına ve 5 eğimine aittir, çünkü $x + 1 = x - (-1)$.

## Teorem

Şimdi nokta-eğim biçiminin, her nokta ve her eğim için doğruyu verdiğini ispatlayalım.

::: theorem thm:tpt-point-slope (Bir noktadan geçen ve eğimi verilen doğru)
$L$, $P = (x_1, y_1)$ noktasından geçen ve eğimi $m$ olan doğru olsun. O zaman $L$, şu denklemin grafiğidir:
$$y - y_1 = m(x - x_1).$$
$y = mx + b$ biçiminde bu, $y = mx + (y_1 - m x_1)$ doğrusudur. Yani $L$'nin $y$-keseni $y_1 - m x_1$'dir.
:::

::: proof
Bir $C = (x, y)$ noktasının, ancak ve ancak koordinatları denklemi sağlıyorsa $L$ üzerinde olduğunu gösteririz. İki durum vardır.

Durum 1: $x \neq x_1$. Bölüm 2'deki teste göre $C$, ancak ve ancak $P$'den $C$'ye eğim $m$ ise $L$ üzerindedir, yani ancak ve ancak şu eşitlik doğruysa:
$$\frac{y - y_1}{x - x_1} = m.$$
$x - x_1$ sayısı 0 değildir. Bu yüzden iki tarafı onunla çarpabiliriz ve tekrar bölebiliriz. Yani bu koşul $y - y_1 = m(x - x_1)$ ile aynı şeyi söyler.

Durum 2: $x = x_1$. O zaman denklemin sağ tarafı $m \times 0 = 0$ olur, yani denklem $y = y_1$ olur, bu da $C = P$ demektir. $P$ ise $L$'nin birinci koordinatı $x_1$ olan tek noktasıdır. Gerçekten de $L$'nin bu birinci koordinata sahip ikinci bir noktası olsaydı, $L$ alt alta duran iki noktadan geçerdi ve $L$ düşey olurdu. Ama $L$'nin eğimi var, yani düşey değildir. Bu durumda da $C$, ancak ve ancak denklemi sağlıyorsa $L$ üzerindedir.

Son olarak denklemi açarız: $y - y_1 = mx - m x_1$, yani $y = mx + (y_1 - m x_1)$. Bu, $y = mx + b$ biçimidir ve $y$-keseni $y_1 - m x_1$'dir.
:::

Son satır, $b$'yi bulmak için ikinci bir yol verir. Bilinen noktayı $y = mx + b$ içine koyun ve $b$ için çözün: $y_1 = m x_1 + b$, yani $b = y_1 - m x_1$. İki yol da aynı sayıyı verir, çünkü ikisi de aynı denklemden gelir.

## Nokta-eğim biçimini kullanmak

::: example ex:tpt-use (Bir noktadan ve bir eğimden denkleme)
$(-3, 4)$ noktasından geçen ve eğimi $-2$ olan doğrunun denklemini nokta-eğim biçiminde ve $y = mx + b$ biçiminde yazın.

Adım 1. Sayıları okuyun: $x_1 = -3$, $y_1 = 4$ ve $m = -2$.

Adım 2. Bunları biçimde yerine koyun: $y - 4 = (-2)(x - (-3))$, yani $y - 4 = -2(x + 3)$.

Adım 3. Parantezi açın: $y - 4 = -2x - 6$.

Adım 4. İki tarafa 4 ekleyin: $y = -2x - 2$.

Adım 5. Noktayla kontrol edin: $(-2) \times (-3) - 2 = 6 - 2 = 4$. $(-3, 4)$ noktası doğru üzerindedir.
:::

::: example ex:tpt-ramp (Rampa)
Baştaki rampa $(2, 1)$ noktasından $-\tfrac{1}{12}$ eğimle geçer. Denklemi $y - 1 = -\tfrac{1}{12}(x - 2)$'dir. $x = 8$ için, yani kapı basamağından 6 m uzakta, yükseklik şudur:
$$y = 1 - \tfrac{1}{12} \times 6 = 1 - \tfrac{1}{2} = \tfrac{1}{2}.$$
Yani rampa orada $\tfrac{1}{2}$ m yüksekliktedir. Rampa, $-\tfrac{1}{12}(x - 2) = -1$ olduğunda, yani $x - 2 = 12$ ve $x = 14$ iken, 0 yüksekliğinde sokağa ulaşır. Rampa planda 12 m uzunluğundadır.
:::

## Bir doğru, birçok denklem

@fig:tpt-point-slope içindeki doğru $(2, 1)$ noktasından ve $(6, 7)$ noktasından da geçer. Bu yüzden nokta-eğim biçiminde iki denklemi vardır:
$$y - 1 = \tfrac{3}{2}(x - 2) \quad \text{ve} \quad y - 7 = \tfrac{3}{2}(x - 6).$$
Farklı görünürler. Ama ikisini de açın. Birincisi $y = \tfrac{3}{2}x - 3 + 1 = \tfrac{3}{2}x - 2$ verir. İkincisi $y = \tfrac{3}{2}x - 9 + 7 = \tfrac{3}{2}x - 2$ verir. $y = mx + b$ biçiminde aynı denklemdirler, yani aynı doğruyu anlatırlar. Bu her zaman olur. Bölüm 3'teki teoreme göre düşey olmayan bir doğrunun $y = mx + b$ biçiminde yalnızca bir denklemi vardır. Yani bir doğrunun nokta-eğim biçimindeki bütün denklemleri, her noktası için bir tane, açıldığında aynı $y = mx + b$ denklemi olur.

Demek ki bir doğrunun nokta-eğim biçiminde çok denklemi vardır, ama $y = mx + b$ biçiminde yalnızca bir tane. Nokta-eğim biçimi çabuk yazılır. $y = mx + b$ biçimi ise doğruları karşılaştırmak ve cevap vermek için kullanılandır.

::: example ex:tpt-not-form (Örnek olmayan bir durum)
$2(y - 1) = x - 4$ denklemi nokta-eğim biçiminde değildir, çünkü $y - 1$'in önünde 2 çarpanı vardır. Yine de bir doğruyu anlatır. İki tarafı 2'ye bölün: $y - 1 = \tfrac{1}{2}(x - 4)$. Şimdi nokta-eğim biçimindedir; noktası $(4, 1)$, eğimi $\tfrac{1}{2}$'dir.

$y - 3 = 2(x^{2} - 1)$ denklemi de nokta-eğim biçiminde değildir ve bu biçime sokulamaz. Parantezin içinde $x$ değil $x^{2}$ vardır. Grafiği bir doğru değildir: $(0, 1)$ noktasından $(1, 3)$ noktasına eğim 2, $(1, 3)$ noktasından $(2, 9)$ noktasına eğim 6'dır.
:::

## Düşey doğrular

Nokta-eğim biçimi bir eğim ister. Düşey bir doğrunun eğimi tanımsızdır, bu yüzden nokta-eğim biçiminde bir denklemi yoktur. Denklemi, Bölüm 3'teki gibi, $x = x_1$'dir. Burada $x_1$, doğrunun herhangi bir noktasının birinci koordinatıdır. Örneğin $(5, -2)$ noktasından geçen düşey doğru $x = 5$'tir.

::: pitfall pit:tpt-sign (Noktanın işareti)
Minh, $y - 4 = 2(x + 3)$ denkleminin noktasını $(3, 4)$ diye okuyor. Ama biçimde eksi işaretleri var: $y - y_1$ ve $x - x_1$. $x + 3 = x - (-3)$ olduğundan nokta $(-3, 4)$'tür. Kontrol edin: $x = -3$ için sağ taraf $2 \times 0 = 0$, yani $y = 4$ olur. $x = 3$ için sağ taraf 12 ve $y = 16$ olur, 4 değil. Noktayla yapılan hızlı bir kontrol bu hatayı yakalar.
:::

::: check chk:tpt-point-slope
1. $y - 6 = 3(x - 2)$, $y + 1 = -\tfrac{1}{2}(x - 4)$ ve $y = 5(x + 2)$ denklemlerinin noktasını ve eğimini verin.
2. $(1, -5)$ noktasından geçen ve eğimi 4 olan doğrunun denklemini nokta-eğim biçiminde ve $y = mx + b$ biçiminde yazın.
3. $y - 2 = -3(x - 1)$ ve $y + 4 = -3(x - 3)$ denklemlerinin aynı doğruyu anlattığını gösterin.
4. $(-2, 7)$ ve $(-2, 1)$ noktalarından geçen doğrunun denklemini nokta-eğim biçiminde yazabilir misiniz? Bu doğrunun denklemini yazın.
:::
