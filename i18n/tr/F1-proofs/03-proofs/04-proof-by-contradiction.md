---
title: Çelişkiyle ispat
source: content/F1-proofs/03-proofs/04-proof-by-contradiction.md
source_hash: "b7bfdeb2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir dedektifin iki şüphelisi var. Önce birincinin suçlu olduğunu varsayıyor, sonra onun o sırada başka bir kentte olduğunu buluyor. Varsayım imkânsız bir sonuca götürdüğü için onu bırakıyor. Matematik aynı hamleyi kullanır, ama katı bir kuralla: imkânsız sonuç, $0 = 1$ gibi yanlış bir önerme ya da bir önermeyle onun değillemesi olmalıdır.

Bir $P$ önermesinin **çelişkiyle ispat** (proof by contradiction) yönteminde $\neg P$ varsayılır ve bundan yanlış bir önerme çıkarılır. O zaman $\neg P$ doğru olamaz, yani $P$ doğrudur. Bölüm 1'in diliyle: $\neg P \Rightarrow F$ doğruysa ve $F$ yanlışsa, modus tollens gereğince $\neg P$ yanlıştır.

“$P$ ise $Q$” önermesini çelişkiyle ispatlamak için $P$ ile $\neg Q$ birlikte varsayılır, tıpkı @fig:pf-proof-shapes içindeki resmin (c) parçasında olduğu gibi. Bir koşullu önermenin değillemesi “$P$ ve $Q$ değil” olduğu için bu, aynı kuraldır.

::: example ex:pf-no-largest (En büyük tam sayı yoktur)
İddia: en büyük tam sayı yoktur.

İspat. En büyük bir $N$ tam sayısı olduğunu varsayalım. O zaman her $n$ tam sayısı için $N \ge n$ olur. Şimdi $N + 1$ bir tam sayıdır, bu yüzden $N \ge N + 1$ ve dolayısıyla $0 \ge 1$ olur. Bu yanlıştır. Demek ki en büyük tam sayı yoktur.
:::

## Rasyonel ve irrasyonel sayılar

Kesirleri okuldan biliyorsunuz. İspatlarda kullandığımız tanım şudur.

::: definition def:pf-rational (Rasyonel ve irrasyonel sayılar)
$q \ne 0$ olmak üzere $x = \frac{p}{q}$ olacak biçimde $p$ ve $q$ tam sayıları varsa, $x$ gerçek sayısına **rasyonel sayı** (rational number) denir. Rasyonel olmayan bir gerçek sayıya **irrasyonel sayı** (irrational number) denir. Rasyonel sayılar kümesini $\mathbb{Q}$ ile gösteririz.
:::

::: lean def:pf-rational
:::

Buna göre $\frac34$, $-5 = \frac{-5}{1}$ ve $0.125 = \frac18$ rasyoneldir. Bir rasyonel sayının birçok yazılışı vardır: $\frac34 = \frac68 = \frac{-9}{-12}$. $p$ ve $q$ ikisi de çiftse, her ikisinden de 2'yi sadeleştirebiliriz. Yeni payda eskisinin yarısıdır, bu yüzden birkaç adımdan sonra sadeleştirme durur. O zaman $p$ ve $q$ ikisi birden çift değildir. Demek ki her rasyonel sayı, ikisi birden çift olmayan $p$ ve $q$ tam sayılarıyla $\frac{p}{q}$ biçiminde yazılabilir.

Rasyonel olmayan gerçek sayılar var mı? @fig:pf-square-diagonal içindeki gibi kenarı 1 olan bir kare çizin. Pisagor teoremine göre $d$ köşegeni için $d^2 = 1^2 + 1^2 = 2$ olur. Yani $d = \sqrt2$. İkinci parça aynı olguyu Pisagor'suz gösterir: köşegen üzerindeki kare, birim karenin dört yarısından oluşur.

::: figure fig:pf-square-diagonal {fig=f1-square-diagonal width=0.8}
(a) Birim kare ve köşegeni $d$. (b) Köşegen üzerindeki kare, her biri birim karenin yarısı olan dört üçgenden oluşur, bu yüzden alanı $d^2 = 2$'dir.
:::

::: theorem thm:no-rational-square-two (2'nin rasyonel karekökü yoktur)
$x^2 = 2$ olan rasyonel bir $x$ sayısı yoktur. Yani $\sqrt2$ irrasyoneldir.
:::

::: proof
Çelişki elde etmek için $x$'in rasyonel olduğunu ve $x^2 = 2$ olduğunu varsayalım. $x = \frac{p}{q}$ yazalım; burada $p$ ve $q$ tam sayılardır, $q \ne 0$ ve ikisi birden çift değildir. O zaman $\frac{p^2}{q^2} = 2$ olur, yani
$$ p^2 = 2q^2 . $$
Demek ki $p^2$ çifttir. @prop:square-even-iff gereğince $p$ çifttir, bir $k$ tam sayısı için $p = 2k$ olsun. O zaman $4k^2 = 2q^2$ olur, yani $q^2 = 2k^2$. Demek ki $q^2$ çifttir ve @prop:square-even-iff bir kez daha uygulanırsa $q$ çifttir. Şimdi $p$ ve $q$ ikisi de çifttir. Bu, $p$ ve $q$'nun seçimiyle çelişir. Demek ki $x^2 = 2$ olan rasyonel bir $x$ yoktur.
:::

::: lean thm:no-rational-square-two
:::

İspatın biçimine bakın. Bütün kesirler hakkında bir olguya ihtiyaç vardı: hiçbir kesir $\sqrt2$'ye eşit değildir. Doğrudan bir ispat her kesri kontrol etmek zorunda kalırdı ve bu imkânsızdır. Çelişkiyle ispat ise genel bir kesir alır ve onun var olamayacağını gösterir.

## İkinci bir ispat: iniş yöntemi

Yunanlıların resimli bir ispatı vardı. $a$ ve $c$ pozitif tam sayılar olmak üzere $\sqrt2 = \frac{c}{a}$ olduğunu varsayın. O zaman dik kenarları $a$, hipotenüsü $c$ olan, ikisi de tam sayı olan ikizkenar bir dik üçgen vardır. Bu tür bütün üçgenler arasından, dik kenarı $a$ en küçük olanı alın.

Şimdi üçgeni @fig:pf-descent içindeki gibi katlayın. Hipotenüs üzerinde $BD = a$ olan $D$ noktasını işaretleyin ve $D$'den hipotenüse dik olan doğruyu çizin. Bu doğru, dik kenarları $c - a$ ve hipotenüsü $2a - c$ olan daha küçük bir $ADE$ ikizkenar dik üçgenini kesip ayırır.

::: figure fig:pf-descent {fig=f1-sqrt2-descent width=0.6}
İniş. Büyük üçgenin kenarları $a$ ve $c$ tam sayılarıysa, boyalı üçgenin kenarları $c - a$ ve $2a - c$ tam sayılarıdır ve o daha küçüktür. Bu sonsuza kadar sürüp gidemez.
:::

İddiayı $c^2 = 2a^2$ eşitliğinden cebirle kontrol edelim. Yeni üçgen, $(2a - c)^2 = 2(c - a)^2$ ise ikizkenar ve diktir. Sol taraf $4a^2 - 4ac + c^2 = 6a^2 - 4ac$ olur. Sağ taraf $2c^2 - 4ac + 2a^2 = 6a^2 - 4ac$ olur. İkisi eşittir. $1 < \sqrt2 < 2$ olduğu için $a < c < 2a$ olur, bu yüzden yeni dik kenar $c - a$, $a$'dan küçük bir pozitif tam sayıdır. Bu, $a$'nın en küçük dik kenar olarak seçilmesiyle çelişir.

Demek ki böyle bir üçgen yoktur ve $\sqrt2$, $\frac{c}{a}$ olamaz. Bu türden bir ispat iniş yoluyla ispattır: bir örnekten daha küçük bir örnek üretir ve tam sayılar sonsuza kadar küçülemez.

::: pitfall pit:pf-hidden-direct (Kılık değiştirmiş doğrudan ispat)
Bazı ispatlar “$Q$ değil diyelim” der, sonra varsayımı kullanmadan $Q$'yu doğrudan ispatlar ve sonra “çelişki” der. Varsayım hiçbir iş görmemiştir. Onu silin, elinizde daha kısa bir doğrudan ispat kalır. Çelişkiyi, $\neg Q$ varsayımı size üzerinde çalışacak bir şey verdiğinde kullanın.
:::

::: check chk:pf-contradiction
1. En küçük pozitif rasyonel sayının olmadığını çelişkiyle ispatlayın.
2. @thm:no-rational-square-two ispatında, ispat $p$ ve $q$'nun ikisi birden çift olmadığı bilgisini nerede kullanıyor?
3. $\sqrt4$'ün irrasyonel olduğunu aynı yolla ispatlamaya çalışırsanız ispatın hangi adımı çöker?
:::
