---
title: "Faz düzlemi"
source: content/N4-ordinary-differential-equations/11-phase-plane/index.md
source_hash: "99253e6e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Sürtünmesiz bir sarkaç $x'' = -\sin x$ denklemine uyar ve temel fonksiyonlarla yazılmış hiçbir formül onun çözümlerini vermez. Yine de @fig:phpl-opening bütün çözümleri aynı anda gösteriyor. Her eğri, $x$ açısı ile $y = x'$ hızının düzlemindeki bir yörüngedir. Kapalı eğriler ileri geri salınımlardır, üstteki ve alttaki dalgalı eğriler tepeden aşan dönmelerdir. $(\pm\pi, 0)$ noktalarındaki eyerlerden geçen vurgu renkli eğriler ise iki hareket türünü birbirinden ayırır. Bu bölüm, $x' = f(x, y)$, $y' = g(x, y)$ sistemi için böyle bir resmi denklemlerden nasıl çizeceğinizi ve resmin gösterdiğini nasıl ispatlayacağınızı öğretir.

::: figure fig:phpl-opening {fig=n4-phpl-opening width=1.0}
$[-3\pi, 3\pi] \times [-3, 3]$ üzerinde $x' = y$, $y' = -\sin x$ sarkacının yörüngeleri. Kapalı yörüngeler $(2k\pi, 0)$ denge konumlarını (noktalar) çevreler. Ayırıcı eğriler (vurgu renginde), $\tfrac12 y^2 - \cos x = 1$ düzeyinde $((2k + 1)\pi, 0)$ eyerlerini (içi boş daireler) birleştirir. Bunların dışında sarkaç tepeden aşar: eksenin üstünde sağa, altında sola doğru.
:::

Bölüm 2 doğrusal sistemlerin portrelerini çizdi, Bölüm 3 ise yörüngelerin kesişmediğini ispatladı. Bölüm 9 ve 10, her seferinde bir denge noktasını, doğrusallaştırma ve Lyapunov fonksiyonlarıyla inceler. Burada ise bütün düzleme bakıyoruz. Sıfır eğimli eğriler düzlemi, alanın sabit bir kadrana baktığı bölgelere ayırır. Bir potansiyel kuyusundaki parçacık için ve Lotka ile Volterra'nın avcıları ve avları için, bir ilk integral yörüngelerin kapalı eğriler olduğunu gösterir ve bir integral onların periyotlarını verir. Bir eğrinin indisi, alanın eğri boyunca kaç kez döndüğünü sayar. Bu, deformasyonla değişmeyen bir tam sayıdır ve yerel bilgilerden global sonuçlar çıkarmayı sağlar: her periyodik yörünge, indisleri toplamı $1$ olan denge noktalarını çevreler. Son olarak Bendixson ve Dulac ölçütü, Green teoremiyle periyodik yörüngeleri dışlar. Bölüm 12 ise periyodik yörünge bulan Poincaré-Bendixson teoremini ispatlar.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- düzlemsel bir sistemin faz portresini, denge noktalarından, onların türlerinden, sıfır eğimli eğrilerinden ve her bölgedeki alan yönünden elle çizmek ve bir programla kontrol etmek;
- $x'' = -V'(x)$ denkleminin enerjisini kullanarak portreyi $V$ grafiğinden okumak ve kapalı bir yörüngenin periyodunu bir integral olarak hesaplamak;
- Lotka-Volterra sisteminin açık kadrandaki bütün yörüngelerinin kapalı olduğunu ispatlamak ve nüfusların bir periyot boyunca ortalamalarını hesaplamak;
- kapalı bir eğrinin indisini hesaplamak, denge noktalarından kaçınan bir homotopide değişmediğini ispatlamak ve onu dönme açılarının toplamı olarak hesaplamak;
- her denge noktası türünün indisini bulmak ve toplam teoremini kullanarak bir periyodik yörüngenin toplam indisi $1$ olan denge noktalarını çevrelemesi gerektiğini göstermek;
- gradyan sistemleri için ve bir Dulac fonksiyonuyla periyodik yörüngeleri dışlamak.

## Ön koşullar

Bölüm 2'den düzlemsel doğrusal sistemlerin türlerini (@thm:lsys-classification), Bölüm 3'ten yörüngeleri (@def:exu-orbit, @prop:exu-orbits-disjoint) ve ilk integralleri (@def:exu-first-integral, @ex:exu-pendulum-energy), Bölüm 1'den Runge-Kutta yöntemini (@alg:foe-rk4) bilmeniz gerekir. Bölüm 9'daki doğrusallaştırma bir denge noktasının türüne karar verir ve onu bu biçimiyle kullanırız. N2'den dolanım sayısını (@def:winding-number, @thm:winding-integer), Jordan eğri teoremini (@thm:jordan-curve) ve Green teoremini akı biçiminde (@prop:green-flux-form) bilmeniz gerekir.
