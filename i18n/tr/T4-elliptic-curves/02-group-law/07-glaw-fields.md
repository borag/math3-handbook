---
title: Başka cisimler üzerinde grup
source: content/T4-elliptic-curves/02-group-law/07-glaw-fields.md
source_hash: "51445981"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Grup işlemi yalnızca cisim işlemlerini kullanır, bu yüzden her cisim bir grup verir. Bu kısımda gerçek sayılara, karmaşık sayılara ve sonlu cisimlere bakıyoruz.

## Daha büyük cisimler daha büyük gruplar verir

$K \subset L$ cisimler olsun ve $E$, $K$ üzerinde bir eliptik eğri olsun. O zaman $E$, aynı $\Delta \neq 0$ ile $L$ üzerinde de bir eliptik eğridir ve $E(K) \subset E(L)$ olur. @prop:glaw-formulas içindeki formüller $K$ içinde ve $L$ içinde aynı sonucu verir, bu yüzden $E(K)$, $E(L)$'nin bir alt grubudur.

$\mathbb{Q}$ üzerindeki bir eğri için bu, $E(\mathbb{Q}) \subset E(\mathbb{R}) \subset E(\mathbb{C})$ sonucunu verir. $\mathbb{F}_p$ üzerinde ise $E(\mathbb{F}_p) \subset E(\mathbb{F}_{p^n})$ sonucunu verir.

## Gerçek noktalar

$E$, $a, b \in \mathbb{R}$ ve $\Delta \neq 0$ olmak üzere $y^2 = x^3 + ax + b$ eğrisi olsun ve $f(x) = x^3 + ax + b$ alalım. Bir gerçek nokta için $f(x) \geq 0$ gerekir. $\Delta = 16\operatorname{disc}(f)$ değerinin işareti, $f$'nin gerçek köklerinin sayısını belirler.

- $\Delta < 0$ ise $f$'nin tek bir gerçek kökü $e$ vardır ve gerçek noktalar $[e, \infty)$ üzerinde tek bir eğri oluşturur.
- $\Delta > 0$ ise $f$'nin gerçek kökleri $e_1 < e_2 < e_3$ olur ve gerçek noktalar $[e_1, e_2]$ üzerinde bir oval ile $[e_3, \infty)$ üzerinde bir dal oluşturur.

Projektif düzlemde dal ile $O$ kapalı bir eğri oluşturur, bu yüzden $E(\mathbb{R})$ bir ya da iki kapalı eğridir (@fig:glaw-real). $O$'yu içeren parçaya $E^0(\mathbb{R})$ diyelim.

::: proposition prop:glaw-real-components (Gerçek noktalar)
$E$, $\mathbb{R}$ üzerinde $y^2 = x^3 + ax + b$ eğrisi olsun. O zaman $E^0(\mathbb{R})$, $E(\mathbb{R})$'nin bir alt grubudur. $\Delta < 0$ ise $E^0(\mathbb{R})$, $E(\mathbb{R})$'nin tamamıdır. $\Delta > 0$ ise $E^0(\mathbb{R})$'nin indeksi 2'dir ve oval onun diğer yan kümesidir.
:::

::: proof
$\Delta < 0$ için ispatlanacak bir şey yoktur, o hâlde $\Delta > 0$ olsun. Ana adım şudur: gerçek bir doğru ovali, katlılıklarıyla sayıldığında 0 ya da 2 noktada keser.

Bu, düşey doğrular ve sonsuzdaki doğru için açıktır. $y = mx + c$ doğrusu $E$'yi $g(x) = f(x) - (mx + c)^2$ değerinin sıfır olduğu yerlerde keser. $e_2 < \xi < e_3$ olacak şekilde bir $\xi$ seçin. O zaman $g(\xi) \leq f(\xi) < 0$ olur, büyük $x$ için ise $g(x) > 0$ olur. Bu yüzden $g$'nin $(\xi, \infty)$ içinde tek sayıda kökü vardır ve bunlar dal üzerindeki noktalardır. Diğer gerçek kökler, yani 1 ya da 3 sayısından bu tek sayının çıkarılmasıyla kalanlar, oval üzerindeki noktalardır.

Şimdi $P, Q \in E^0(\mathbb{R})$ olsun. Bunlardan geçen doğru ovali 0 ya da 2 noktada keser, bu yüzden $P * Q$ oval üzerinde değildir. Bir yansıma her parçayı korur, bu yüzden $P + Q$ ve $-P$, $E^0(\mathbb{R})$ içindedir.

$P$ oval üzerinde ve $Q \in E^0(\mathbb{R})$ olsun. Bunlardan geçen doğru ovali $P$'de keser, yani $P * Q$'da da keser ve $P + Q$ oval üzerindedir. Tersine, oval üzerindeki bir $P'$ için $P$ ve $P'$'den geçen doğrunun üçüncü noktası $E^0(\mathbb{R})$ içindedir, bu yüzden $P + P' \in E^0(\mathbb{R})$ olur. $P' = P$ için bu, $2P \in E^0(\mathbb{R})$ sonucunu verir, dolayısıyla $P' - P \in E^0(\mathbb{R})$ olur ve indeks 2'dir.
:::

Daha fazlası doğrudur: $E^0(\mathbb{R})$, çember grubu $\mathbb{R}/\mathbb{Z}$ ile izomorftur ve böylece şu izomorfizmalar elde edilir:
$$ E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \quad (\Delta < 0) , \qquad E(\mathbb{R}) \cong \mathbb{R}/\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z} \quad (\Delta > 0) . $$
İspat karmaşık noktalar üzerinden gider; bu noktaların kafesi karmaşık eşlenik alma altında kendine gönderilir. @exr:glaw-real-circles ispatı tamamlar.

::: figure fig:glaw-real {fig=t4-glaw-real width=0.95}
Üstte: $\Delta < 0$ olan $y^2 = x^3 - 2$ eğrisinin gerçek noktaları tek parça oluşturur ve grup bir çemberdir. Altta: $\Delta > 0$ olan $y^2 = x^3 - x$ eğrisinin gerçek noktaları, $O$'dan geçen $E^0(\mathbb{R})$ dalını ve bir ovali oluşturur ve grup iki çemberdir. Sağda her grup çemberler olarak çizilmiştir; $O$ işaretlidir ve 2-burulma noktaları gösterilmiştir.
:::

$E(\mathbb{Q})$'nun sonlu bir alt grubu $E(\mathbb{R})$ içinde yer alır, bu yüzden devirlidir ya da $\mathbb{Z}/2\mathbb{Z}$ ile devirli bir grubun çarpımıdır. $y^2 = x^3 - x$ için $O$, $(0, 0)$, $(\pm 1, 0)$ rasyonel noktaları $\mathbb{Z}/2\mathbb{Z} \times \mathbb{Z}/2\mathbb{Z}$ grubunu oluşturur.

## Karmaşık noktalar

$\mathbb{C}$ üzerinde $Y = 2y$ ile eğri, $g_2^3 - 27g_3^2 = \Delta \neq 0$ olmak üzere $Y^2 = 4x^3 - g_2x - g_3$ olur. @thm:ell-uniformization gereğince bu değişmezlere sahip bir $\Lambda$ kafesi vardır ve $\Phi(z) = (\wp(z), \wp'(z))$, eğri üzerine bir grup izomorfizmasıdır (@prop:ell-torus-curve, @eq:ell-group-law). Böylece şu izomorfizmalar elde edilir:
$$ E(\mathbb{C}) \cong \mathbb{C}/\Lambda \cong \mathbb{R}/\mathbb{Z} \times \mathbb{R}/\mathbb{Z} . $$
Bu yüzden mertebesi $n$'yi bölen noktalar $\mathbb{Z}/n\mathbb{Z} \times \mathbb{Z}/n\mathbb{Z}$ grubunu oluşturur. Bölüm 8 bunu ayrıntılı olarak gösterir.

## Sonlu bir cisim üzerindeki noktalar

$\mathbb{F}_p$ üzerinde $x$ için $p$ değer vardır ve her birinin en çok iki $y$ değeri vardır, bu yüzden $E(\mathbb{F}_p)$ en çok $2p + 1$ elemanlı sonlu bir değişmeli gruptur. Bu grup devirli grupların çarpımıdır (@thm:fab-structure) ve Bölüm 6 iki çarpanın yettiğini gösterir.

::: example ex:glaw-f5-points (Beş elemanlı cisim üzerindeki dokuz nokta)
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisini alın. Bu, @ex:glaw-delta-f5 gereğince bir eliptik eğridir. $\mathbb{F}_5$ içindeki kareler $0$, $1 = (\pm 1)^2$ ve $4 = (\pm 2)^2$'dir.

| $x$ | 0 | 1 | 2 | 3 | 4 |
|:---|---:|---:|---:|---:|---:|
| $x^3 + x + 1$ | 1 | 3 | 1 | 1 | 4 |
| $y$ | $1, 4$ | yok | $1, 4$ | $1, 4$ | $2, 3$ |

Demek ki sekiz afin nokta vardır ve $O$ ile birlikte grubun 9 elemanı olur.
:::

Mertebesi 9 olan bir grup $\mathbb{Z}/9\mathbb{Z}$ ya da $\mathbb{Z}/3\mathbb{Z} \times \mathbb{Z}/3\mathbb{Z}$ grubudur. $P = (0, 1)$ noktasındaki teğetin eğimi $\mathbb{F}_5$ içinde $1/2 = 3$'tür, bu yüzden $x_3 = 9 \equiv 4$ ve $y_3 = -13 \equiv 2$ olur. Devam edersek şunları buluruz:
$$ P = (0, 1), \; 2P = (4, 2), \; 3P = (2, 1), \; 4P = (3, 4), \; 5P = (3, 1), $$
$$ 6P = (2, 4), \; 7P = (4, 3), \; 8P = (0, 4), \; 9P = O . $$

::: proposition prop:glaw-f5-cyclic (Mertebesi dokuz olan devirli bir grup)
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin grubu, $(0, 1)$ tarafından üretilen ve mertebesi 9 olan devirli bir gruptur.
:::

::: proof
Liste $3P \neq O$ ve $9P = O$ olduğunu gösterir, bu yüzden $P$'nin mertebesi 9'dur.
:::

$P$ ve $2P$'den geçen doğru $y = 4x + 1$ doğrusudur. Bu doğrunun $\mathbb{F}_5^2$ içindeki beş noktasından üçü eğri üzerindedir: $P$, $2P$ ve $(2, 4) = 6P$. Böylece $P + 2P = -6P = 3P$ olur. Kalanlar ızgarasında doğru üst kenardan çıkar ve alttan geri gelir (@fig:glaw-fp-grid).

::: figure fig:glaw-fp-grid {fig=t4-glaw-fp-grid width=0.7}
$\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisinin dokuz noktası, $5 \times 5$ kalanlar ızgarasında ve $P = (0, 1)$ noktasının katlarıyla etiketlenmiş olarak gösterilmiştir. $P$ ve $2P$'den geçen $y = 4x + 1$ doğrusu ızgaranın etrafında dolanır ve eğri üzerindeki üçüncü noktası $6P = (2, 4)$'tür.
:::

`ellcurve` test dosyası dokuz nokta olduğunu ve bütün toplamların eğri üzerinde kaldığını kontrol eder. Ayrıca $(0, 1)$ noktasının katlarını $9P = O$ noktasına kadar bir listeyle karşılaştırır. Bölüm 7, $E(\mathbb{F}_p)$ gruplarını kriptografi ve çarpanlara ayırma için kullanır.

::: check chk:glaw-fields
1. $y^2 = x^3 + 1$ için $E(\mathbb{R})$ kaç bileşene sahiptir?
2. $\mathbb{F}_5$ üzerinde $y^2 = x^3 + x + 1$ eğrisindeki $P = (0, 1)$ için $P + 8P$ değerini formülleri kullanmadan hesaplayın.
3. $\mathbb{F}_p$ üzerindeki bir eğrinin neden en çok $2p + 1$ noktası vardır?
:::
