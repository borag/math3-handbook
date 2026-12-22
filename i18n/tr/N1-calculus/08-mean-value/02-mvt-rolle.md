---
title: Rolle teoremi
source: content/N1-calculus/08-mean-value/02-mvt-rolle.md
source_hash: "38e1567f"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Başladığı ve bittiği yükseklik aynı olan türevlenebilir bir fonksiyon bir yerde dönmek zorundadır ve dönüş noktasında teğet doğrusu yataydır. Rolle teoremi budur. İspatı iki sonucu birleştirir: uç değer teoremi fonksiyonun döndüğü bir nokta verir, Fermat kuralı da orada yatay teğeti verir.

::: theorem thm:rolle (Rolle teoremi)
$f$, $[a, b]$ üzerinde sürekli ve $(a, b)$ üzerinde türevlenebilir olsun; $a < b$ ve $f(a) = f(b)$ olsun. O zaman $f'(c) = 0$ olacak biçimde bir $c \in (a, b)$ vardır.
:::

::: proof
@thm:extreme-value ile $f$ fonksiyonunun $[a, b]$ üzerinde bir en büyük değeri $M$ ve bir en küçük değeri $m$ vardır. $M = m$ ise $f$ sabittir ve her $c \in (a, b)$ için $f'(c) = 0$ olur. $M > m$ ise $M$ ya da $m$, ortak değer olan $f(a) = f(b)$ değerinden farklıdır. Diyelim ki $M$ farklıdır ve $f(c) = M$ olsun. O zaman $c$, $a$ ya da $b$ değildir, yani $c \in (a, b)$. $c$ noktasındaki maksimum bir yerel maksimumdur ve $f$ fonksiyonu $c$ noktasında türevlenebilir. @thm:fermat-extremum ile $f'(c) = 0$ olur. $m$ durumu da aynıdır.
:::

::: lean thm:rolle
:::

@fig:mvt-rolle içinde teorem iki nokta verir.

::: figure fig:mvt-rolle {fig=n1-rolle width=0.8}
$f(x) = 1 + \tfrac15 x(x - 2.6)(x - 4)$ fonksiyonunun $[0, 4]$ üzerindeki grafiği; $f(0) = f(4) = 1$. Rolle teoremi yatay teğetli en az bir nokta verir. Bu fonksiyonun böyle iki noktası vardır: $1.03$ civarında bir yerel maksimum ve $3.37$ civarında bir yerel minimum. Teğet doğruları renkli olarak işaretlenmiştir.
:::

Teorem bütün varsayımlarına ihtiyaç duyar. $[-1, 1]$ üzerinde $|x|$ fonksiyonunun uçlardaki değerleri eşittir ama türevi $-1$ ya da $1$'dir ve hiçbir zaman 0 değildir; fonksiyon 0 noktasında türevlenebilir değildir. $[0, 1]$ üzerinde, $x < 1$ için $f(x) = x$ ve $f(1) = 0$ olan fonksiyon $(0, 1)$ üzerinde türevlenebilirdir ve $f' = 1$ olur; fonksiyon 1 noktasında sürekli değildir. Teorem bir $c$ noktasının var olduğunu söyler, ama nerede olduğunu söylemez. @fig:mvt-rolle içinde iki nokta bir ikinci dereceden denklemin kökleridir, ama çoğu fonksiyon için bunların bir formülü yoktur.

Rolle teoremi kökleri sayar. $r < s$ olmak üzere $f(r) = f(s) = 0$ ise $f'$ fonksiyonunun $r$ ile $s$ arasında bir kökü vardır. Yani $f$ fonksiyonunun iki kökü arasında $f'$ fonksiyonunun bir kökü bulunur ve $f'$ fonksiyonunun bir aralıkta kökü yoksa $f$ fonksiyonunun orada en fazla bir kökü vardır.

::: example ex:mvt-one-root (Tek bir kök)
$x^5 + x - 1 = 0$ denkleminin tek bir gerçek kökü vardır. $f(x) = x^5 + x - 1$ olsun. O zaman $f(0) = -1 < 0 < 1 = f(1)$ olur, bu yüzden @thm:intermediate-value ile $f$ fonksiyonunun $(0, 1)$ içinde bir kökü vardır. $f$ fonksiyonunun $r < s$ olan iki kökü olsaydı Rolle teoremi $f'(c) = 0$ olan bir $c$ verirdi. Ama her $x$ için $f'(x) = 5x^4 + 1 \ge 1$ olur. Demek ki kök tektir.
:::

Rolle bu teoremi bu ortamda, polinom denklemlerinin kökleri için bir araç olarak buldu; notlar daha fazlasını anlatır. @exr:mvt-poly-roots, $n$. dereceden bir polinomun en fazla $n$ gerçek kökü olduğunu ispatlamak için bu teoremi kullanır.

::: pitfall pit:mvt-rolle-converse
Rolle teoremi, bir $c$ için $f'(c) = 0$ ise $f(a) = f(b)$ olduğunu söylemez. $[0, 2]$ üzerinde $x^3 - 3x$ fonksiyonu için $f'(1) = 0$ olur, ama $f(0) = 0$ ve $f(2) = 2$'dir. Teorem yalnızca eşit değerlerden yatay teğete gider.
:::

::: check chk:mvt-rolle
1. $[0, 2]$ üzerinde $x^2 - 2x$ için Rolle teoreminin varsayımlarını kontrol edin ve teoremin verdiği bütün $c$ noktalarını bulun.
2. $x^3 + 2x + 1 = 0$ denkleminin tek bir gerçek kökü olduğunu ispatlayın.
3. $[-1, 1]$ üzerinde $f(x) = 1 - x^{2/3}$ olsun. O zaman $f(-1) = f(1) = 0$ olur. $f'(c) = 0$ olan bir $c$ var mı? Rolle teoreminin hangi varsayımı sağlanmıyor?
:::
