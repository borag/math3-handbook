---
title: Bire bir, örten ve bire bir örten fonksiyonlar
source: content/F1-proofs/05-functions/04-injective-surjective.md
source_hash: "ae84a249"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

30 öğrencilik bir sınıfta her öğrencinin bir sırası var. İki öğrenci aynı sırayı paylaşıyor mu? Her sıra dolu mu? İlk soru “öğrenciden sıraya” fonksiyonunun bire bir olup olmadığını, ikinci soru örten olup olmadığını sorar. Bu kısımda bu iki özelliği tanımlıyor, nasıl ispatlanacaklarını gösteriyor ve bileşkenin bu özellikleri koruduğunu ispatlıyoruz.

## Bire bir fonksiyonlar

::: definition def:injective (Bire bir fonksiyon)
$A$'nın farklı elemanlarının değerleri farklıysa bir $f \colon A \to B$ fonksiyonuna **bire bir** (injective) denir: her $a, a' \in A$ için
$$ f(a) = f(a') \implies a = a' . $$
Bire bir bir fonksiyona injeksiyon da denir (İngilizcede “injection” ya da “one-to-one function”).
:::

Tanım, “$a \neq a'$ ise $f(a) \neq f(a')$” önermesinin karşıt tersini kullanır. Bölüm 3 gereğince iki biçim aynı şeyi söyler, ama denklemli biçimi kullanmak daha kolaydır. Bu biçim bir ispat şablonu verir.

- $f$'nin bire bir olduğunu ispatlamak için: $f(a) = f(a')$ olacak şekilde $a, a' \in A$ alın ve $a = a'$ sonucunu çıkarın.
- $f$'nin bire bir olmadığını ispatlamak için: $a \neq a'$ ve $f(a) = f(a')$ olan iki eleman bulun.

Bir ok diyagramında, $B$'nin hiçbir elemanı iki ok almıyorsa $f$ bire birdir.

::: example ex:fun-injective-linear (Doğrusal bir fonksiyon bire birdir)
$f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = 3x + 2$ olsun. $f(x) = f(x')$ olacak şekilde $x, x' \in \mathbb{R}$ alın. O zaman $3x + 2 = 3x' + 2$ olur, yani $3x = 3x'$ ve $x = x'$ bulunur. Demek ki $f$ bire birdir.
:::

::: example ex:fun-square-not-injective (Kare alma, gerçek sayılarda bire bir değildir)
$g \colon \mathbb{R} \to \mathbb{R}$, $g(x) = x^2$ olsun. O zaman $g(-1) = g(1) = 1$ ve $-1 \neq 1$ olduğundan $g$ bire bir değildir. Ama $h \colon [0, \infty) \to \mathbb{R}$, $h(x) = x^2$ fonksiyonu bire birdir. $x, x' \geq 0$ ve $x^2 = x'^2$ ise $0 = x^2 - x'^2 = (x - x')(x + x')$ olur. Yani $x = x'$ ya da $x + x' = 0$ olur. İkinci durumda iki sayı da en az 0 olduğu için $x = x' = 0$ bulunur.
:::

İkinci örnek, tanım kümesinin önemli olduğunu gösterir. Aynı formül, daha küçük bir tanım kümesinde bire bir bir fonksiyon verir.

## Örten fonksiyonlar

::: definition def:surjective (Örten fonksiyon)
$B$'nin her elemanı $f$'nin bir değeriyse bir $f \colon A \to B$ fonksiyonuna **örten** (surjective) denir: her $b \in B$ için $f(a) = b$ olan bir $a \in A$ vardır. Başka bir deyişle görüntü kümesi $f(A)$, $B$'nin tamamıdır. Örten bir fonksiyona sürjeksiyon ya da $B$ üzerine bir fonksiyon da denir.
:::

Bu önerme “her $b$ için öyle bir $a$ vardır” biçimindedir ve böyle bir önermenin nasıl ispatlanacağını Bölüm 2 anlatıyor.

- $f$'nin örten olduğunu ispatlamak için: keyfî bir $b \in B$ alın ve $f(a) = b$ olan bir $a \in A$ bulun. Çoğu zaman $a$'yı $f(a) = b$ denklemini $a$ için çözerek bulursunuz. Sonra bu $a$'nın $A$ içinde olduğunu ve işe yaradığını kontrol edersiniz.
- $f$'nin örten olmadığını ispatlamak için: her $a \in A$ için $f(a) \neq b$ olacak şekilde bir $b \in B$ bulun.

Bir ok diyagramında, $B$'nin her elemanı en az bir ok alıyorsa $f$ örtendir.

::: example ex:fun-surjective-linear (Girdi için çözmek)
Yine $\mathbb{R}$ üzerinde $f(x) = 3x + 2$ olsun ve $y \in \mathbb{R}$ alın. $3x + 2 = y$ olan $x$'i istiyoruz. Çözünce $x = \tfrac{y - 2}{3}$ bulunur. Bu bir gerçek sayıdır ve $f(\tfrac{y - 2}{3}) = (y - 2) + 2 = y$ olur. Demek ki $f$ örtendir.
:::

::: example ex:fun-integers-maps (Tam sayılarda iki dönüşüm)
1. $d \colon \mathbb{Z} \to \mathbb{Z}$, $d(n) = 2n$ bire birdir, çünkü $2n = 2n'$ ise $n = n'$ olur. Örten değildir, çünkü görüntü kümesi çift tam sayılar kümesidir ve $1$'i içermez.
2. $q \colon \mathbb{Z} \to \mathbb{Z}$, $q(n) = \lfloor n / 2 \rfloor$ olsun. Burada $\lfloor x \rfloor$, $x$'ten büyük olmayan en büyük tam sayıdır. Her $m \in \mathbb{Z}$ için $q(2m) = m$ olduğundan örtendir. Bire bir değildir, çünkü $q(0) = q(1) = 0$.
:::

## Bire bir örten fonksiyonlar

::: definition def:bijective (Bire bir örten fonksiyon)
Hem bire bir hem örten olan fonksiyona **bire bir örten** (bijective) denir. Bire bir örten bir fonksiyona bijeksiyon ya da bire bir eşleme de denir.
:::

Bire bir örten bir $f \colon A \to B$ fonksiyonu, $A$'nın elemanlarını $B$'nin elemanlarıyla eşler: $B$'nin her elemanı tek bir ok alır. @ex:fun-injective-linear ve @ex:fun-surjective-linear örneklerinde görüldüğü gibi $\mathbb{R}$ üzerinde $f(x) = 3x + 2$ fonksiyonu bire bir örtendir. @fig:injective-surjective içindeki resim olabilecek dört durumu gösteriyor.

::: figure fig:injective-surjective {fig=f1-injective-surjective width=1.0}
Dört fonksiyon. (a) Bire bir: sağdaki hiçbir eleman iki ok almıyor, ama $b$ hiç ok almıyor. (b) Örten: sağdaki her eleman bir ok alıyor ve $b$ iki ok alıyor. (c) Bire bir örten: sağdaki her eleman tek bir ok alıyor. (d) Ne bire bir ne örten.
:::

::: pitfall pit:fun-domain-codomain-matter
“$x \mapsto x^2$ bire bir mi?” sorusunun, tanım kümesi ve değer kümesi belirlenmeden bir cevabı yoktur. $\mathbb{R}$'den $\mathbb{R}$'ye kural ne bire bir ne örtendir. $[0, \infty)$'dan $\mathbb{R}$'ye bire birdir ama örten değildir. $\mathbb{R}$'den $[0, \infty)$'a örtendir ama bire bir değildir. $[0, \infty)$'dan $[0, \infty)$'a bire bir örtendir.
:::

Sonlu kümelerde bu iki özellik, büyüklükler hakkında bir şey söyler. $f \colon A \to B$ bire bir ise $A$'nın elemanlarının değerleri hep farklıdır, bu yüzden $B$'nin en az $\lvert A \rvert$ elemanı vardır. $f$ örten ise $B$'nin her elemanı $A$'nın bir elemanının değeridir, bu yüzden $A$'nın en az $\lvert B \rvert$ elemanı vardır. Dolayısıyla sonlu kümeler arasında bire bir örten bir fonksiyon yalnızca kümelerin eleman sayıları eşitse vardır. Tersinden bakınca bu, güvercin yuvası ilkesidir: $\lvert A \rvert > \lvert B \rvert$ ise $A$'dan $B$'ye hiçbir fonksiyon bire bir değildir. Bölüm 10, büyüklüklerin karşılaştırılmasını sonsuz kümelere genişletir ve aracı olarak bire bir örten fonksiyonları kullanır.

## Bileşke özellikleri korur

::: proposition prop:comp-injective (Bire bir fonksiyonların bileşkesi bire birdir)
$f \colon A \to B$ ve $g \colon B \to C$ bire bir ise $g \circ f$ bire birdir.
:::

::: proof
$(g \circ f)(a) = (g \circ f)(a')$, yani $g(f(a)) = g(f(a'))$ olacak şekilde $a, a' \in A$ alın. $g$ bire bir olduğu için $f(a) = f(a')$ olur. $f$ bire bir olduğu için $a = a'$ olur.
:::

::: proposition prop:comp-surjective (Örten fonksiyonların bileşkesi örtendir)
$f \colon A \to B$ ve $g \colon B \to C$ örten ise $g \circ f$ örtendir.
:::

::: proof
$c \in C$ alın. $g$ örten olduğu için $g(b) = c$ olan bir $b \in B$ vardır. $f$ örten olduğu için $f(a) = b$ olan bir $a \in A$ vardır. O zaman $(g \circ f)(a) = g(f(a)) = g(b) = c$ olur.
:::

İki ispat zıt yönlerde ilerler. Bire birlik ispatı $C$'den başlar ve önce $g$'yi kullanarak $A$'ya geri döner. Örtenlik ispatı da $C$'den başlar, önce $B$'den sonra $A$'dan bir eleman seçer. İki önerme birlikte bire bir örten fonksiyonlar için sonucu verir.

::: corollary cor:fun-comp-bijective (Bire bir örten fonksiyonların bileşkesi bire bir örtendir)
$f \colon A \to B$ ve $g \colon B \to C$ bire bir örten ise $g \circ f$ bire bir örtendir.
:::

::: proof
@prop:comp-injective gereğince bileşke bire birdir, @prop:comp-surjective gereğince de örtendir.
:::

::: lean cor:fun-comp-bijective
:::

::: check chk:fun-inj-surj
1. $f \colon \mathbb{R} \to \mathbb{R}$, $f(x) = x^3$ fonksiyonunun bire bir olup olmadığına ve örten olup olmadığına karar verin. Her gerçek sayının gerçek bir küpkökü olduğunu kullanın.
2. Aynı kararı $g \colon \mathbb{N} \to \mathbb{N}$, $g(n) = n + 1$ için verin.
3. $\{1, 2, 3\}$ kümesinden $\{a, b\}$ kümesine bire bir bir fonksiyon var mı? Örten bir fonksiyon var mı?
:::
