---
title: Bir cebirsel kapanışın varlığı ve tekliği
source: content/A5-galois-theory/11-algebraic-closure/02-aclo-closure.md
source_hash: "3a2f4519"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\overline{\mathbb{Q}}$ cismini $\mathbb{C}$ içinde bulduk. $\mathbb{F}_p$ ya da $\mathbb{F}_p(t)$ gibi bir cisim bilinen hiçbir cebirsel kapalı cismin içinde yer almaz, bu yüzden bir tane inşa etmemiz gerekir. Bu kısım, onu her polinom için bir değişken içeren bir polinom halkasından inşa eder, sonra sonucun izomorfizmaya kadar tek olduğunu gösterir.

## Cebirsel kapanışlar

::: definition def:aclo-closure (Cebirsel kapanış)
$K$ bir cisim olsun. $L$, $K$ üzerinde cebirsel ve $L$ cebirsel kapalı ise bir $L/K$ genişlemesine $K$'nin bir **cebirsel kapanış**ı (algebraic closure) denir. $K$'nin bir cebirsel kapanışını $\overline{K}$ ile yazarız.
:::

İki koşul zıt yönlere çeker. $K$ üzerinde cebirsel olmak $L$'yi küçük tutar, cebirsel kapalı olmak ise $L$'yi büyük yapar. @prop:aclo-qbar-closed gereğince $\overline{\mathbb{Q}}$, $\mathbb{Q}$'nun bir cebirsel kapanışıdır. $[\mathbb{C} : \mathbb{R}] = 2$ olduğundan $\mathbb{C}$, $\mathbb{R}$'nin bir cebirsel kapanışıdır. Ama $\pi$, $\mathbb{Q}$ üzerinde cebirsel olmadığından $\mathbb{C}$, $\mathbb{Q}$'nun bir cebirsel kapanışı değildir. Daha genel olarak, $L/K$ herhangi bir genişleme ve $L$ cebirsel kapalı ise $L$'nin $K$ üzerinde cebirsel elemanları $K$'nin bir cebirsel kapanışını oluşturur. Bu da yine @prop:aclo-qbar-closed ile görülür.

## Artin'in inşası

Kök eklemek, tek bir polinomun bir kökünü verir (@cor:rquo-root-exists). Her polinomun kökünü bir anda elde etmek için Artin her polinom için bir değişken aldı.

::: theorem thm:aclo-existence (Her cismin bir cebirsel kapanışı vardır)
$K$ bir cisim olsun. O zaman $K$'nin bir cebirsel kapanışı vardır.
:::

::: proof
**Adım 1: her polinom için bir kök.** $S$, $K[x]$ içinde derecesi en az 1 olan monik polinomların kümesi olsun. $R = K[x_f : f \in S]$, her $f \in S$ için bir $x_f$ değişkeni bulunan polinom halkası olsun ve $I$, $R$'nin $f(x_f)$ elemanlarıyla üretilen ideali olsun.

$I \neq R$ olduğunu iddia ediyoruz. $1 \in I$ olduğunu varsayalım. O zaman bazı $f_1, \dots, f_n \in S$ ve $g_1, \dots, g_n \in R$ için
$$ 1 = g_1 f_1(x_{f_1}) + \dots + g_n f_n(x_{f_n}) $$
olur. $g_i$ yalnızca sonlu sayıda değişken kullanır. @thm:splf-existence gereğince, içinde her $f_i$ polinomunun bir $\alpha_i$ kökü bulunan sonlu bir $F/K$ genişlemesi vardır. $x_{f_i}$ yerine $\alpha_i$, diğer her değişken yerine 0 koyun. Bu bir $R \to F$ halka homomorfizmasıdır. Her $f_i(x_{f_i})$ elemanını $f_i(\alpha_i) = 0$ elemanına gönderir, bu yüzden sağ tarafı 0'a, sol tarafı 1'e gönderir. Bu imkânsızdır, dolayısıyla $I \neq R$.

@prop:rquo-maximal-exists gereğince $I$, $R$'nin bir $\mathfrak{m}$ maksimal idealinin içinde yer alır. $E_1 = R/\mathfrak{m}$ olsun. Bu bir cisimdir ve bir cisim homomorfizması bire bir olduğundan $K \to E_1$ dönüşümü bire birdir. Yani $E_1$, $K$'nin bir genişlemesidir. Her $f \in S$ için, $f(x_f) \in \mathfrak{m}$ olduğundan $x_f$'nin sınıfı $\bar x_f$, $f(\bar x_f) = 0$ eşitliğini sağlar. Böylece her $f \in S$'nin $E_1$ içinde bir kökü vardır. $E_1$ cismi $K$ üzerinde cebirsel olan $\bar x_f$ elemanlarıyla üretilir, bu yüzden @thm:fext-algebraic-subfield gereğince $E_1$, $K$ üzerinde cebirseldir.

**Adım 2: tekrar.** Adım 1'i $E_1$'e uygulayıp $E_2$'yi, sonra $E_2$'ye uygulayıp $E_3$'ü elde edin ve böyle sürdürün. Bu, $K \subseteq E_1 \subseteq E_2 \subseteq \cdots$ zincirini verir. Bu zincirde $E_n$ üzerinde derecesi en az 1 olan her polinomun $E_{n+1}$ içinde bir kökü vardır. $E$, zincirin birleşimi olsun. Herhangi iki eleman tek bir $E_n$ içinde yer aldığından $E$ bir cisimdir.

**Adım 3: $E$ bir cebirsel kapanıştır.** Her $E_{n+1}$, $E_n$ üzerinde cebirseldir, dolayısıyla @thm:fext-algebraic-tower ve tümevarımla her $E_n$, $K$ üzerinde cebirseldir. Yani $E$, $K$ üzerinde cebirseldir. $f \in E[x]$ derecesi en az 1 olan bir polinom olsun. Sonlu sayıdaki katsayıları bir $E_n$ içinde yer alır, bu yüzden $f$'nin $E_{n+1} \subseteq E$ içinde bir kökü vardır. Demek ki $E$ cebirsel kapalıdır.
:::

@fig:aclo-artin içindeki resim, $K = \mathbb{Q}$ için 1. adımı gösterir.

::: figure fig:aclo-artin {fig=a5-aclo-artin width=0.95}
$K = \mathbb{Q}$ için Artin'in inşası. Solda: $R$ halkasında $x^2 - 2$, $x^2 + 1$ ve $x^3 - x - 1$ gibi her monik $f$ polinomu için bir $x_f$ değişkeni vardır ve $I$ ideali $f(x_f)$ elemanlarıyla üretilir. Sağda: $E_1 = R/\mathfrak{m}$ cisminde $\bar x_f$ sınıfı $f$'nin bir köküdür, yani her rasyonel polinomun $E_1$ içinde bir kökü vardır.
:::

$E_1$ cismi şimdiden bir seçime, yani Zorn lemmasından gelen $\mathfrak{m}$ maksimal idealine bağlıdır. Bu yüzden ispat $\overline{K}$'yi somut bir biçimde tanımlamaz. $K = \mathbb{Q}$ için, sonraki teorem gereğince $\overline{\mathbb{Q}}$'ya izomorf bir cisim verir ama onu $\mathbb{C}$ içine yerleştirmez. $E_1$'in zaten cebirsel kapalı olduğu gösterilebilir, yani 2. adıma gerek yoktur, ama bunun ispatı daha uzundur.

::: pitfall pit:aclo-one-polynomial (Her seferinde tek polinomun kökleri yetmez)
Polinomların parçalanma cisimlerini birbiri ardına almak, polinomları sıralanabilen sayılabilir bir cisim için işe yarar (@exr:aclo-countable-construction). $\mathbb{Q}(t_r : r \in \mathbb{R})$ gibi bir cisim için polinomlar bir dizi hâlinde sıralanamaz ve $\mathbb{N}$ ile indekslenen bir parçalanma cismi zinciri hepsine hiçbir zaman ulaşmaz. $R$ halkası hepsini aynı anda ele alır.
:::

## Gömmelerin genişletilmesi

Teklik, gömmeler hakkındaki bir teoremden gelir. Bölüm 2, bir izomorfizmayı $K$'den $K(\alpha)$'ya genişletmişti (@thm:splf-extension). Zorn lemması bunu, hedef cebirsel kapalı olduğu sürece herhangi bir cebirsel genişlemeye genişletir.

::: theorem thm:aclo-uniqueness (Gömmelerin genişletilmesi ve teklik)
$L/K$ cebirsel bir genişleme, $C$ cebirsel kapalı bir cisim ve $\sigma \colon K \to C$ bir cisim homomorfizması olsun.

1. Her $c \in K$ için $\tau(c) = \sigma(c)$ olan bir $\tau \colon L \to C$ homomorfizması vardır.
2. Ayrıca $L$ cebirsel kapalıysa ve $C$, $\sigma(K)$ üzerinde cebirselse, böyle her $\tau$ bir izomorfizmadır.

Özel olarak, $L$ ve $L'$, $K$'nin iki cebirsel kapanışıysa $K$ üzerinde birim dönüşüm olan bir $L \to L'$ izomorfizması vardır.
:::

::: proof
1. $P$, $K \subseteq M \subseteq L$ olan bir ara cisim $M$ ve $\sigma$'yı genişleten bir $\rho \colon M \to C$ homomorfizmasından oluşan $(M, \rho)$ ikililerinin kümesi olsun. $P$'yi, $M \subseteq M'$ ve $\rho'$, $\rho$'yu genişletiyorsa $(M, \rho) \leq (M', \rho')$ olacak şekilde sıralayın. $P$ boş değildir, çünkü $(K, \sigma)$'yı içerir. Bir $(M_i, \rho_i)$ zincirinin bir üst sınırı vardır: $M_i$'lerin birleşimi $M$ bir cisimdir ve $a \in M_i$ için $\rho(a) = \rho_i(a)$ onun üzerinde iyi tanımlı bir homomorfizmadır. Zorn lemması (@thm:fld-zorn) gereğince $P$'nin bir maksimal elemanı $(M, \rho)$ vardır.

$M \neq L$ olsun ve $\alpha \in L \setminus M$ alın. Bu eleman $M$ üzerinde cebirseldir; minimal polinomu $m$ olsun. $m$'nin katsayılarına Bölüm 2'deki gibi $\rho$ uygulanarak elde edilen $m^\rho$ polinomunun, $C$ cebirsel kapalı olduğundan $C$ içinde bir $\beta$ kökü vardır. @thm:splf-extension gereğince $\rho$, $\alpha \mapsto \beta$ olan bir $M(\alpha) \to C$ homomorfizmasına genişler. Bu, $(M, \rho)$'nun maksimallığıyla çelişir. Demek ki $M = L$ ve $\tau = \rho$.

2. $\tau(L)$ imgesi $L$'ye izomorf bir cisimdir, dolayısıyla cebirsel kapalıdır. $c \in C$ olsun. Bu eleman $\sigma(K) \subseteq \tau(L)$ üzerinde cebirseldir, bu yüzden $\tau(L)$ üzerindeki minimal polinomunun derecesi @thm:aclo-closed-equiv gereğince 1'dir. Yani $c \in \tau(L)$ ve $\tau$ örtendir. Bir cisim homomorfizması bire bir olduğundan $\tau$ bir izomorfizmadır.

Son ifade için $C = L'$ alın ve $\sigma$, $K \to L'$ içerme dönüşümü olsun. $L'$, $K$ üzerinde cebirseldir, dolayısıyla 2. madde uygulanır.
:::

Teoremdeki izomorfizma tek değildir. $K = \mathbb{R}$ ve $L = L' = \mathbb{C}$ alın. Hem birim dönüşüm hem de karmaşık eşlenik alma $\mathbb{R}$ üzerinde izomorfizmadır. $K = \mathbb{Q}$ için $\overline{\mathbb{Q}}$'nun $\mathbb{Q}$ üzerinde sayılamaz sayıda otomorfizması vardır (@exr:aclo-galois-qbar). Bu yüzden “bir” cebirsel kapanış deriz ve $\overline{K}$ onu yalnızca sabitlemediğimiz bir izomorfizmaya kadar adlandırır.

Teoremin 1. maddesinin kendine özgü bir kullanımı da vardır. $K$'nin her cebirsel genişlemesi $K$ üzerinde $\overline{K}$ içine gömülür. Böylece $K$'nin bütün cebirsel genişlemelerine tek bir cismin alt cisimleri gibi bakabiliriz. $K = \mathbb{Q}$ için her sayı cismi $\overline{\mathbb{Q}}$ içine, dolayısıyla $\mathbb{C}$ içine gömülür.

## Sonlu bir cismin cebirsel kapanışı

$K = \mathbb{F}_p$ için kapanış, sonlu alt cisimleriyle tanımlanabilir. Ana araç şudur (@thm:ffld-subfields): $\mathbb{F}_{p^n}$'nin alt cisimleri, $m \mid n$ olan $\mathbb{F}_{p^m}$ cisimleridir.

::: proposition prop:aclo-fpbar ($\mathbb{F}_p$'nin cebirsel kapanışı)
$\Omega$, $\mathbb{F}_p$'nin bir cebirsel kapanışı olsun.

1. Her $m \geq 1$ için $\Omega$'nın $p^m$ elemanlı tek bir alt cismi vardır, o da $x^{p^m} - x$'in köklerinin kümesidir. Ona $\mathbb{F}_{p^m}$ deyin.
2. Ancak ve ancak $m \mid n$ ise $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$ olur.
3. $\Omega$, $\mathbb{F}_{p^{1!}} \subset \mathbb{F}_{p^{2!}} \subset \mathbb{F}_{p^{3!}} \subset \cdots$ zincirinin birleşimidir.
:::

::: proof
1. $x^{p^m} - x$ polinomu $\Omega$ üzerinde parçalanır ve türevi $-1$'dir, bu yüzden $p^m$ farklı kökü vardır. Bu kökler @thm:ffld-existence gereğince bir cisim oluşturur. $F^\times$'in mertebesi $p^m - 1$ olduğundan, $p^m$ elemanlı her $F$ alt cismi her $a \in F$ için $a^{p^m} = a$ eşitliğini sağlar. Yani $F$, köklerin kümesinin içindedir ve iki kümenin eleman sayısı aynıdır.
2. Bu, @thm:ffld-subfields sonucunun $\mathbb{F}_{p^n}$ cismine uygulanmasıdır, çünkü iki cisim de $\Omega$ içinde yer alır ve her biri kendi büyüklüğündeki tek alt cisimdir.
3. $n! \mid (n + 1)!$ olduğundan 2. madde gereğince bu cisimler bir zincir oluşturur. $\alpha \in \Omega$ olsun. O, $\mathbb{F}_p$ üzerinde bir $m$ derecesiyle cebirseldir, bu yüzden $\mathbb{F}_p(\alpha)$ cisminin $p^m$ elemanı vardır ve 1. madde gereğince $\mathbb{F}_{p^m}$'ye eşittir. $m \mid m!$ olduğundan 2. madde $\alpha \in \mathbb{F}_{p^{m!}}$ sonucunu verir.
:::

@fig:aclo-fpbar içindeki resim, 3. maddedeki zinciri ve $m \mid 12$ için $\mathbb{F}_{p^m}$ alt cisimlerini gösterir.

::: figure fig:aclo-fpbar {fig=a5-aclo-fpbar width=0.95}
Solda: birleşimi $\overline{\mathbb{F}}_p$ olan $\mathbb{F}_{p^{n!}}$ cisimlerinin $\mathbb{F}_p \subset \mathbb{F}_{p^2} \subset \mathbb{F}_{p^6} \subset \mathbb{F}_{p^{24}} \subset \mathbb{F}_{p^{120}}$ zinciri. Sağda: bölünebilirliğe göre sıralanmış, $m \mid 12$ için $\mathbb{F}_{p^m}$ alt cisimleri. Her biri $\mathbb{F}_{p^{24}}$ içinde, dolayısıyla zincirin içinde yer alır.
:::

Önerme elemanları saymayı da sağlar. $\Omega$'nın bir elemanı, $\mathbb{F}_{64}$ içinde olup $\mathbb{F}_8$, $\mathbb{F}_4$ ve $\mathbb{F}_2$ has alt cisimlerinin hiçbirinde olmadığında $\mathbb{F}_2$ üzerindeki derecesi tam olarak 6'dır. $\mathbb{F}_8 \cap \mathbb{F}_4 = \mathbb{F}_2$ olduğundan böyle $64 - 8 - 4 + 2 = 54$ eleman vardır. $\mathbb{F}_2$ üzerinde indirgenemez her altıncı derece polinomun kökleri bunlardan 6 tanesidir, bu yüzden $54/6 = 9$ tane indirgenemez altıncı derece polinom vardır.

Her cebirsel kapalı cisim gibi $\Omega$ da sonsuzdur. Sonlu kümelerin sayılabilir birleşimi olarak sayılabilirdir (@prop:card-countable-union). Sıfırdan farklı elemanlarının hepsi birim köktür, çünkü sıfırdan farklı her $a \in \mathbb{F}_{p^m}$ için $a^{p^m - 1} = 1$ olur.

## Sonsuz Galois teorisine doğru

Bölüm 12, bir cebirsel kapanışın otomorfizmalarını inceler. $\Omega = \overline{\mathbb{F}}_p$ için $\operatorname{Fr}(a) = a^p$ Frobenius dönüşümü, $\Omega$'nın $\mathbb{F}_p$ üzerinde bir otomorfizmasıdır. Her $\mathbb{F}_{p^n}$'ye kısıtlaması, $n$ mertebeli devirli $\operatorname{Gal}(\mathbb{F}_{p^n}/\mathbb{F}_p)$ grubunu üretir (@thm:ffld-galois-cyclic). Ancak $\operatorname{Fr}$'nin kuvvetleri $\Omega$'nın bütün otomorfizmaları değildir. Bölüm 12 geri kalanları bulur ve bu grubun profinit tam sayıların $\widehat{\mathbb{Z}}$ grubu olduğu ortaya çıkar.

$\overline{\mathbb{Q}}$ cisminin $\mathbb{Q}$ üzerindeki otomorfizmalarının grubu, $\overline{\mathbb{Q}}$ içindeki her sonlu Galois $L/\mathbb{Q}$ genişlemesi için kısıtlama yoluyla $\operatorname{Gal}(L/\mathbb{Q})$ grubunun üzerine örten biçimde gider (@thm:aclo-uniqueness). Karmaşık eşlenik alma bu grubun bir elemanıdır. Bu yüzden $\mathbb{Q}$ üzerindeki her sonlu Galois grubu bu grubun bir bölüm grubudur. Bu grup cebirsel sayı teorisinin ana nesnesidir ve tam olarak anlaşılmaktan çok uzaktır.

::: check chk:aclo-closure
1. $\mathbb{C}$, $\mathbb{Q}(i)$'nin bir cebirsel kapanışı mıdır? $\overline{\mathbb{Q}}$ öyle midir?
2. $K = \mathbb{F}_2$ için Artin'in inşasında, 1. ve 2. dereceden monik polinomların değişkenlerini adlandırın. Hangi $\bar x_f$ sınıfları $\mathbb{F}_2$ içinde yer alır?
3. $\mathbb{F}_{p^{n!}}$ cisminin $\mathbb{F}_{p^{5}}$, $\mathbb{F}_{p^8}$ ve $\mathbb{F}_{p^9}$ cisimlerini içermesi için en küçük $n$'yi bulun.
:::
