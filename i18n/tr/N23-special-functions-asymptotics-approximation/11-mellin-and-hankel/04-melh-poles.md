---
title: Açılımlar ve kutuplar
source: content/N23-special-functions-asymptotics-approximation/11-mellin-and-hankel/04-melh-poles.md
source_hash: "e19c4685"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Bir açılımdan kutuplara

$e^{-x}$'in dönüşümü $\operatorname{Re} s > 0$ için $\Gamma(s)$'dir, ama $\Gamma$ sola doğru devam eder ve her $-n \le 0$ tam sayısında bir kutbu vardır. Oradaki rezidüsü $\frac{(-1)^n}{n!}$, $e^{-x}$'in kuvvet serisinde $x^n$'nin katsayısıdır. Bu bir rastlantı değildir.

Bir integrale ihtiyacımız vardır. $\operatorname{Re} s > -\lambda$ ve $k \ge 0$ tam sayısı için $x = e^{-u}$ değişken değiştirmesi şunu verir:
$$ \int_0^1 x^\lambda (\ln x)^k \, x^{s-1} \, dx = (-1)^k \int_0^\infty u^k e^{-(s + \lambda) u} \, du = \frac{(-1)^k \, k!}{(s + \lambda)^{k+1}} . $$ {#eq:melh-term-integral}

::: theorem thm:melh-direct (0'daki bir açılımdan kutuplar) {lean="none: Mathlib has no continuation of mellin from an expansion at 0"}
$f$, $(0, \infty)$ üzerinde yerel integrallenebilir olsun ve $a < b$ gerçek sayıları için, $x \to 0+$ iken $f(x) = O(x^{-a})$, $x \to \infty$ iken $f(x) = O(x^{-b})$ olsun. $M > -a$ gerçek olsun ve şunu varsayalım:
$$ f(x) = \sum_{j=1}^{J} c_j \, x^{\lambda_j} (\ln x)^{k_j} + O(x^M) \qquad (x \to 0+) $$ {#eq:melh-expansion}
Burada $c_j \ne 0$ karmaşık sayılar, $\lambda_j < M$ gerçek sayılar, $k_j \ge 0$ tam sayılardır ve $(\lambda_j, k_j)$ çiftlerinin hepsi birbirinden farklıdır. O zaman $f^*$'ın $-M < \operatorname{Re} s < b$ şeridine meromorf bir devamı vardır ve
$$ f^*(s) - \sum_{j=1}^{J} c_j \, \frac{(-1)^{k_j} \, k_j!}{(s + \lambda_j)^{k_j + 1}} $$ {#eq:melh-singular-parts}
farkı orada holomorftur.
:::

::: proof
$S(x)$, @eq:melh-expansion içindeki toplam olsun. Önce bütün $j$'ler için $\lambda_j \ge -a$ olduğunu gösterelim. $M > -a$ olduğundan $x \to 0+$ iken $S(x) = O(x^{-a})$'dır. $S$'nin terimlerinin büyüme mertebeleri farklıdır, dolayısıyla küçük $x$ için $|S(x)|$, en büyük teriminin modülünün en az yarısıdır. Demek ki bu terim $O(x^{-a})$'dır ve onun üssü, yani bütün $\lambda_j$'lerin en küçüğü, en az $-a$'dır. Dolayısıyla bütün $-\lambda_j$ noktaları $-M < \operatorname{Re} s \le a$ içindedir.

Şimdi $a < \operatorname{Re} s < b$ olsun. O zaman
$$ f^*(s) = \int_0^1 \big( f(x) - S(x) \big) x^{s-1} \, dx + \int_0^1 S(x) \, x^{s-1} \, dx + \int_1^\infty f(x) \, x^{s-1} \, dx . $$
Birinci integral, 0'da $O(x^M)$ olan ve $x > 1$ için 0 olan yerel integrallenebilir bir fonksiyonun Mellin dönüşümüdür. @prop:melh-strip gereğince $\operatorname{Re} s > -M$ için holomorftur. Aynı biçimde üçüncü integral $\operatorname{Re} s < b$ için holomorftur. İkincisi, @eq:melh-term-integral gereğince, @eq:melh-singular-parts içindeki toplamdır, çünkü $\operatorname{Re} s > a \ge -\lambda_j$'dir. Demek ki sağ taraf $-M < \operatorname{Re} s < b$ için meromorftur ve aranan devamdır.
:::

$f$'nin her $M$ için bu türden bir açılımı varsa, $f^*$, $\operatorname{Re} s < b$ için meromorftur. Sonraki satır sözlüktür:
$$ c \, x^\lambda (\ln x)^k \text{, şu noktada: } 0 \quad \longleftrightarrow \quad c \, \frac{(-1)^k \, k!}{(s + \lambda)^{k+1}} \text{, şunun yakınında: } s = -\lambda . $$ {#eq:melh-dictionary}

*Öteki uç.* $x \to \infty$ iken $f(x)$, gerçek bir $M > b$ ile ve bütün $\lambda > -M$ olmak üzere, sonlu sayıda $c \, x^\lambda (\ln x)^k$ teriminin toplamı artı $O(x^{-M})$ olsun. O zaman $f^*$ sağa doğru, $a < \operatorname{Re} s < M$'ye devam eder ve terim şu tekil kısmı verir:
$$ - c \, \frac{(-1)^k \, k!}{(s + \lambda)^{k+1}} . $$ {#eq:melh-dictionary-infinity}
Teoremi, dönüşümü $f^*(-s)$ olan $f(\frac1x)$'e uygularız. Terim, 0'da $c \, (-1)^k x^{-\lambda} (\ln x)^k$ olur, tekil kısmı $c \, k! \, (s - \lambda)^{-k-1}$'dir ve $s \mapsto -s$ @eq:melh-dictionary-infinity ifadesini verir. Demek ki 0'daki bir açılım temel şeridin solundaki kutuplara, $\infty$'daki bir açılım ise, bir eksi işaretiyle, sağdaki kutuplara aittir. @fig:melh-dictionary bunu gösteriyor.

::: figure fig:melh-dictionary {fig=n23-melh-dictionary width=1}
$f(x) = \frac{1}{1 + x}$ için sözlük. Boyalı şerit temel şerittir. Solundaki kutuplar 0'daki açılımın $1, -x, x^2, -x^3$ terimlerine, sağındakiler $\infty$'daki açılımın $\frac1x, -\frac{1}{x^2}, \frac{1}{x^3}, -\frac{1}{x^4}$ terimlerine aittir. $c x^\lambda$ terimi $-\lambda$ noktasının üstünde, rezidü ise altında durur.
:::

::: example ex:melh-both-ends (İki uçtan $\frac{1}{1+x}$'in dönüşümü)
0'da $\frac{1}{1 + x} = \sum_{n=0}^{K} (-1)^n x^n + O(x^{K+1})$'dir. Demek ki $f^*$'ın $s = 0, -1, -2, \dots$ kutupları vardır, hepsi basittir ve $-n$'deki rezidü $(-1)^n$'dir. $\infty$'da $\frac{1}{1 + x} = \sum_{n=1}^{K} (-1)^{n-1} x^{-n} + O(x^{-K-1})$'dir. $x^{-n}$'li terim, $s = n$'de rezidüsü $-(-1)^{n-1} = (-1)^n$ olan bir kutup verir.

Demek ki dönüşümü hesaplamadan onun bütün kutuplarını biliriz: her $n$ tam sayısındaki rezidü $(-1)^n$'dir. $\frac{\pi}{\sin \pi s}$ fonksiyonunun kutupları ve rezidüleri aynıdır; öyle de olmalıdır.
:::

## Kutuplardan bir açılıma

Şimdi geri dönelim. $f^*$'ı biliyoruz ve $f$'nin 0'daki davranışını arıyoruz. @eq:melh-inversion içindeki integral doğrusunu sola kaydırırız ve doğrunun geçtiği her kutup bir rezidü verir (@fig:melh-shift).

::: figure fig:melh-shift {fig=n23-melh-shift width=0.8}
@thm:melh-converse teoreminin ispatındaki yol. Temel şeritteki (boyalı) $\operatorname{Re} s = c$ doğrusu $\operatorname{Re} s = -M$'ye kayar. $\operatorname{Im} s = \pm T$'deki yatay kenarlar üzerindeki integraller 0'a yakınsar. Çarpı işaretleri iki doğru arasındaki kutuplardır.
:::

::: theorem thm:melh-converse (Kutuplardan bir açılım) {lean="none: Mathlib has the inversion of mellin but no theorem that moves the line over poles"}
$f$, $(0, \infty)$ üzerinde sürekli olsun ve $f^*(s)$, $a < \operatorname{Re} s < b$ için mutlak yakınsasın. $M > -a$ gerçek olsun. Şunları varsayalım:

- $f^*$'ın, $-M \le \operatorname{Re} s < b$ şeridini içeren bir açık kümeye meromorf bir devamı vardır;
- bu şeritte sonlu sayıda kutbu vardır ve $\operatorname{Re} s = -M$ doğrusu üzerinde hiç kutbu yoktur;
- en az bir $c \in (a, b)$ için, $-M \le \operatorname{Re} s \le c$ ve $|\operatorname{Im} s| \ge t_0$ iken $|f^*(s)| \le C |s|^{-r}$ olacak biçimde $C$, $t_0 > 0$ ve $r > 1$ vardır.

O zaman her $x > 0$ için
$$ f(x) = \sum_{p} \operatorname{Res}_{s = p} \big( f^*(s) \, x^{-s} \big) + \frac{1}{2\pi i} \int_{-M - i\infty}^{-M + i\infty} f^*(s) \, x^{-s} \, ds , $$ {#eq:melh-converse}
burada $p$, $-M < \operatorname{Re} p \le a$ olan kutupları tarar. İntegralli terim modülce en çok $C_M \, x^M$'dir ve burada $C_M = \frac{1}{2\pi} \int_{-\infty}^\infty |f^*(-M + it)| \, dt < \infty$'dur. Özel olarak, $x \to 0+$ iken $f(x)$ rezidülerin toplamı artı $O(x^M)$'dir.
:::

::: proof
$\operatorname{Re} s = c$ ve $\operatorname{Re} s = -M$ doğruları üzerinde $f^*$ fonksiyonu süreklidir ve büyük $|t|$ için $O(|t|^{-r})$'dir. Demek ki ikisi üzerinde de integrallenebilirdir ve $C_M < \infty$'dur. @thm:melh-inversion gereğince $f(x)$, $\operatorname{Re} s = c$ üzerindeki integraldir.

$T \ge t_0$, bütün $p$ kutupları için $|\operatorname{Im} p|$'den büyük olsun. @thm:res-residue-theorem teoremini $f^*(s) x^{-s}$'ye ve köşeleri $-M \pm iT$ ve $c \pm iT$ olan, pozitif yönde dolaşılan dikdörtgene uygularız. Sağ kenarı yukarı, sol kenarı aşağı gider. $a < \operatorname{Re} s < b$'de kutup yoktur, dolayısıyla içerideki kutuplar teoremin ifadesindekilerdir. Yatay kenarlar üzerinde $|x^{-s}| \le x^M + x^{-c}$ ve $|f^*(s)| \le C T^{-r}$'dir. Demek ki bu kenarların katkısı en çok $2 (c + M) \, C \, T^{-r} (x^M + x^{-c})$'dir ve bu, $T \to \infty$ iken 0'a yakınsar. Bu, @eq:melh-converse eşitliğini verir. Sol doğru üzerinde $|x^{-s}| = x^M$'dir ve sınır bundan çıkar.
:::

$f^*$'ın $-\lambda$'daki tekil kısmı $\frac{A}{(s + \lambda)^{k+1}}$ ise, $x^{-s} = x^\lambda e^{-(s + \lambda) \ln x}$ ile rezidüsü şudur:
$$ \operatorname{Res}_{s = -\lambda} \frac{A \, x^{-s}}{(s + \lambda)^{k+1}} = A \, x^\lambda \, \frac{(-\ln x)^k}{k!} . $$ {#eq:melh-residue}
$A = c \, (-1)^k k!$ için bu $c \, x^\lambda (\ln x)^k$'dir. Demek ki @thm:melh-converse, @eq:melh-dictionary sözlüğünü sağdan sola okur. $\lambda$ sayısı artık karmaşık olabilir. Gerçek $\tau$ için $-\lambda \pm i\tau$'daki bir kutup çifti, $\ln x$'e göre salınan $x^{\lambda} e^{\mp i \tau \ln x}$ terimlerini verir. Onlarla @sec:melh-sums kısmında karşılaşacağız.

*Öteki uç.* $\infty$'daki bir açılım için doğru sağa, $\operatorname{Re} s = M$'ye kayar. Dikdörtgen şimdi $\operatorname{Re} s = c$ doğrusunun sağındadır, dolayısıyla $x \to \infty$ iken $f(x)$, eksi rezidülerin toplamı artı $O(x^{-M})$'dir. Bu eksi işareti, @eq:melh-dictionary-infinity içindeki eksi işaretini götürür.

$f^*$'ın düşey doğrular üzerindeki büyüklüğü, vazgeçilemeyecek bir koşuldur. Uygulamada zor olan kısım da odur. Açılımdan kutuplara giden teorem kutupları verir, ama bir sınır vermez. Sınır dışarıdan gelir: bir $\Gamma$ çarpanı için Stirling formülünden ya da $f$'nin pürüzsüzlüğünden. $f$'nin iki sürekli türevi varsa ve $f$'nin, $x f'$'nün ve $x(xf')'$'nün dönüşümleri bir şeritte mutlak yakınsarsa, $x (x f')'$'nün dönüşümü $s^2 f^*(s)$'dir. Bu, içerideki kapalı şeritlerde sınırlıdır, dolayısıyla orada $f^*(s) = O(|s|^{-2})$'dir. Şeridin solunda daha fazlası gerekir, örneğin $f$'nin 0'da iki kez türevi alınabilen bir açılımı.

@sec:hygf-barnes kısmındaki Barnes integrali aynı düzenekle çalışır. Oradaki doğru iki kutup ailesini ayırır. Bir yana kaydırmak $F(a, b; c; z)$'nin 0'daki kuvvet serisini, öteki yana kaydırmak ise $\infty$'daki açılımını verir.

::: check chk:melh-poles
1. $f$ fonksiyonu süreklidir, 0'da $O(x^{-1})$ ve $\infty$'da $O(e^{-x})$'tir. $x \to 0+$ iken $f(x) = \frac2x - 3 \ln x + 5 + O(x)$'tir. $\operatorname{Re} s > -1$'de $f^*$'ın kutupları nerededir ve tekil kısımlar nedir?
2. $f$ fonksiyonu için $\operatorname{Re} s > 0$ iken $f^*(s) = \frac{\Gamma(s)}{s}$'dir. $f(x)$'in 0'daki terimlerini $O(x^{3/2})$'ye kadar bulun.
3. $e^{-x^2}$'nin dönüşümünün hangi kutupları vardır ve bunlar $x$'in hangi kuvvetlerini gösterir?
:::
