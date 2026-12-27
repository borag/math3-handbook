---
title: Herhangi bir birinci dereceden eşitsizlik ve deneme noktası
source: content/S14-linear-functions/11-half-planes/02-hpl-test.md
source_hash: "2ca23830"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölümün başındaki kulübün $2x + 5y \leq 20$ eşitsizliğini sağlaması gerekiyor. Bu eşitsizlik $y \leq mx + b$ biçiminde değil ama S11'de birinci dereceden eşitsizlikleri çözdüğümüz gibi onu bu biçime getirebiliriz. İki taraftan $2x$ çıkarın: $5y \leq 20 - 2x$. İki tarafı pozitif 5 sayısına bölün: $y \leq -\frac{2}{5}x + 4$. Böylece @thm:hpl-above uyarınca çözümler, $y = -\frac{2}{5}x + 4$ doğrusunun üzerindeki ve altındaki noktalardır. Bu doğru $2x + 5y = 20$ doğrusudur.

## Her birinci dereceden eşitsizlik bir yarı düzlem verir

Aynı adımlar iki bilinmeyenli her [[linear-inequality|birinci dereceden eşitsizlik]] için işe yarar. Yalnızca $y$'nin katsayısının işaretine dikkat etmek gerekir.

::: proposition prop:hpl-general (px + qy < r eşitsizliğinin çözümleri)
$p$, $q$ ve $r$ birer sayı olsun. $p$ ve $q$ aynı anda 0 olmasın.

1. $q > 0$ ise $px + qy < r$ eşitsizliğinin çözümleri $px + qy = r$ doğrusunun altındaki noktalardır.
2. $q < 0$ ise çözümler bu doğrunun yukarısındaki noktalardır.
3. $q = 0$ ise doğru, $x = \frac{r}{p}$ düşey doğrusudur. $p > 0$ iken çözümler doğrunun solundaki noktalar, $p < 0$ iken sağındaki noktalardır.

Böylece çözümler her zaman, sınır doğrusu $px + qy = r$ olan açık bir yarı düzlem oluşturur. $\leq$ için yarı düzlem kapalıdır. $>$ ve $\geq$ için ise öbür yarı düzlemdir.
:::

::: proof
İki taraftan $px$ çıkarın: $qy < r - px$. $q > 0$ ise $q$'ya bölün ve eşitsizliğin yönünü koruyun: $y < -\frac{p}{q}x + \frac{r}{q}$. @thm:hpl-above uyarınca çözümler $y = -\frac{p}{q}x + \frac{r}{q}$ doğrusunun altındadır ve bu doğru $px + qy = r$ doğrusudur. $q < 0$ ise $q$'ya bölmek, S11'deki gibi eşitsizliğin yönünü değiştirir: $y > -\frac{p}{q}x + \frac{r}{q}$. Yani çözümler doğrunun yukarısındadır. $q = 0$ ise $p \neq 0$ olur ve eşitsizlik $px < r$ biçimini alır. $p > 0$ için bu, $x < \frac{r}{p}$ demektir: düşey doğrunun solundaki noktalar. $p < 0$ için $x > \frac{r}{p}$ demektir: sağdaki noktalar. $\leq$ için doğrunun noktaları eklenir, $>$ ve $\geq$ ise öbür tarafı verir.
:::

Örneğin $x \geq 3$ kapalı bir yarı düzlemdir: $x = 3$ düşey doğrusunun üzerindeki ve sağındaki noktalar.

## Deneme noktası

@prop:hpl-general uyarınca çözümler, sınır doğrusunun bir tarafındaki bütün noktalardır ve öbür taraftaki hiçbir nokta çözüm değildir. Bu yüzden tek bir nokta tarafı belirler.

::: proposition prop:hpl-test (Tek bir deneme noktası belirler)
$T$, $px + qy = r$ doğrusu üzerinde olmayan bir nokta olsun. $T$, $px + qy < r$ eşitsizliğinin bir çözümüyse çözümler $T$'nin bulunduğu taraftaki noktalardır. $T$ çözüm değilse çözümler öbür taraftaki noktalardır.
:::

::: proof
@prop:hpl-general uyarınca çözümler, doğrunun iki açık yarı düzleminden birini oluşturur. $T$ bunlardan birinde yer alır. $T$ bir çözümse çözümler $T$'nin yarı düzlemini oluşturur. Değilse öbür yarı düzlemi oluşturur.
:::

$(0, 0)$ en kolay deneme noktasıdır, çünkü $p \times 0 + q \times 0 = 0$ olur. Sınır doğrusu bu noktadan geçmiyorsa onu her zaman kullanabiliriz. @fig:hpl-test bir denemeyi gösteriyor.

::: figure fig:hpl-test {fig=s14-hpl-test width=0.6}
$3x - 2y > 6$ eşitsizliğinin çözümleri. $3x - 2y = 6$ sınır doğrusu, $(2, 0)$ ve $(0, -3)$ noktalarından geçen kesikli çizgidir. $(0, 0)$ deneme noktası bir çözüm değildir, bu yüzden çözümler öbür taraftaki, doğrunun altındaki boyalı yarı düzlemdir.
:::

::: example ex:hpl-origin (3x − 2y > 6 için deneme)
$3x - 2y = 6$ sınır doğrusu $(2, 0)$ ve $(0, -3)$ noktalarından geçer, $(0, 0)$ noktasından geçmez. $(0, 0)$'ı deneyin: $3 \times 0 - 2 \times 0 = 0$ ve $0 > 6$ yanlıştır. Demek ki çözümler doğrunun $(0, 0)$ noktasını içermeyen tarafındadır, yani doğrunun altındadır. Bu, @prop:hpl-general ile uyumludur: eşitsizlik $>$ biçimindedir ve $q = -2 < 0$ olduğu için çözümler doğrunun altındaki yarı düzlemdir.
:::

::: example ex:hpl-on-line (Örnek olmayan bir durum: doğrunun üzerinde bir deneme noktası)
Canan, $x + y \leq 0$ eşitsizliğini $(0, 0)$ ile dener ve doğru olan $0 \leq 0$ sonucunu bulur. $(0, 0)$ noktasının tarafını boyar. Ama $(0, 0)$, $x + y = 0$ sınır doğrusunun üzerindedir. Bu yüzden iki taraftan hiçbirinde yer almaz ve deneme, taraflar hakkında bir şey söylemez. Doğrunun dışındaki bir nokta belirler: $(1, 0)$ için $1 \leq 0$ çıkar ve bu yanlıştır. Demek ki çözümler doğrunun $(1, 0)$ noktasını içermeyen tarafındadır, yani doğrunun altında ve solundadır.
:::

::: example ex:hpl-budget (Kulübün bütçesi)
$2x + 5y \leq 20$ eşitsizliğinin çözümlerini çizin.

Adım 1. $2x + 5y = 20$ sınır doğrusu eksenleri $(10, 0)$ ve $(0, 4)$ noktalarında keser. Doğruyu bu noktalardan geçecek biçimde çizin.

Adım 2. Eşitsizlikte $\leq$ var, bu yüzden doğru kesiksiz çizilir.

Adım 3. $(0, 0)$'ı deneyin: $0 \leq 20$ doğrudur. O hâlde $(0, 0)$ noktasının tarafını, doğrunun altını boyayın.

Adım 4. Hikâyede $x$ ve $y$ kalem ve defter sayısıdır, yani $x \geq 0$ ve $y \geq 0$ olan doğal sayılardır. Kulüp, köşeleri $(0, 0)$, $(10, 0)$ ve $(0, 4)$ olan üçgendeki, koordinatları doğal sayı olan noktaların gösterdiği sayıda kalem ve defter alabilir. $y = 0, 1, 2, 3, 4$ için böyle $11 + 8 + 6 + 3 + 1 = 29$ nokta vardır.
:::

::: pitfall pit:hpl-flip (Yönü değiştirilmeyen bir eşitsizlik)
Bao, $3x - 2y > 6$ eşitsizliğini $-2y > 6 - 3x$ diye, sonra da $y > \frac{3}{2}x - 3$ diye yazar. Doğrunun yukarısını boyar. Ama $-2$'ye bölmek eşitsizliğin yönünü değiştirir: $y < \frac{3}{2}x - 3$. Bir deneme noktası hatayı yakalar: $(0, 0)$ doğrunun yukarısındadır ve bir çözüm değildir.
:::

::: check chk:hpl-test
1. $x + 2y \geq 4$ eşitsizliğinin çözümlerinin tarafını seçmek için $(0, 0)$ deneme noktasını kullanın.
2. $4x + 2y < 8$ eşitsizliğini $y < mx + b$ biçiminde yazın. Çözümler sınır doğrusunun yukarısında mı, altında mı?
3. $x < -1$ eşitsizliğinin çözümlerini anlatın ve sınır doğrusunu nasıl çizdiğinizi söyleyin.
4. $-x + 3y \geq 6$ eşitsizliğinin çözümleri sınır doğrusunun yukarısında mı, altında mı? @prop:hpl-general uyarınca karar verin.
:::
