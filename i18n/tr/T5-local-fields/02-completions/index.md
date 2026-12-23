---
title: "Tamlamalar"
source: content/T5-local-fields/02-completions/index.md
source_hash: "a5ae68e3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Katsayıları $\mathbb{F}_7$'de olan ve $y^2 = 1 + t$ eşitliğini sağlayan bir $y = a_0 + a_1t + a_2t^2 + \cdots$ kuvvet serisi arayın. $a_0 = 1$ ile tam olarak bir tane vardır ve $1 + 4t + 6t^2 + 4t^3$ ile başlar. Şimdi $t$ yerine 7 asalını koyun ve $1 + 7 = 8$'in $\mathbb{Q}_7$'de bir karekökünü arayın. İlk basamak 1 olmak üzere yine tam olarak bir tane vardır ve basamakları $1, 4, 2, 1, \ldots$'dir. İlk ikisi serinin katsayılarıyla aynıdır, üçüncüsü değildir. @fig:lcmp-opening her iki kökü de çarpmayla kontrol eder.

::: figure fig:lcmp-opening {fig=t5-lcmp-opening width=0.95}
İki kökün, dört $a_n$ basamağından hesaplanan kareleri. $c_n$ sayıları, $i + j = n$ olan $a_ia_j$ çarpımlarının toplamlarıdır. (a) $\mathbb{Q}_7$'de çarpımların toplamlarında, bir konum sağa geçen eldeler vardır. (b) $\mathbb{F}_7[[t]]$'de her toplam 7 modülünde indirgenir ve hiç elde aktarılmaz.
:::

Her iki kök de aynı hesaptan gelir. Her adımda 7 modülünde bir doğrusal denklik bir sonraki basamağı verir. İki hesap tek bir noktada ayrılır: $\mathbb{Q}_7$'de basamakların eldeleri vardır, seriler cisminde ise yoktur.

Bu bölüm iki cismin ne kadar çok ortak yanı olduğunu gösterir. Her biri küçük bir cismin, $\mathbb{Q}$'nun ya da $\mathbb{F}_7(t)$'nin, tamlamasıdır. Her eleman, tek bir elemanın kuvvetlerine göre, basamakları sonlu bir kümeden gelen bir seridir. Bir seri, terimleri 0'a gider gitmez yakınsar. Ve tam sayılar halkası kompakttır, dolayısıyla sonsuz bir basamak araması her zaman bir limit bulur. Bu özellikleri olan cisimler yerel cisimlerdir ve kitabın geri kalanı onlar hakkındadır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir cisim tamlandığında neyin aynı kaldığını söylemek ve $\mathbb{Q}$'nun, $\mathbb{F}_q(t)$'nin ve bunların sonlu genişlemelerinin tamlamalarını bulmak;
- Arşimetçi olmayan bir mutlak değeri olan bir tam cisimde bir serinin yakınsayıp yakınsamadığına karar vermek ve terimlerinin sırasını değiştirmek;
- bir elemanı, herhangi bir basamak kümesiyle, bir yerel üretece göre bir seri olarak yazmak ve bir tersi verilen sayıda basamağa kadar hesaplamak;
- periyodik bir katsayı dizisine ait olan rasyonel fonksiyonu bulmak;
- bir cismin yerel kompakt olduğunu ya da olmadığını ispatlamak;
- bir yerel cismin çarpımsal grubunu bir yerel üretecin kuvvetlerine ve birimlere ayırmak.

## Ön koşullar

Bölüm 1'den [[place-of-field|bir cismin yerleri]], diskler, değerlemeler ve $k(t)$'nin yerleri gerekir: @prop:labs-discs, @prop:labs-same-ring ve @thm:labs-rational-places. T2'den Bölüm 11'in Kısım 11.5'e kadar olan parçası gerekir: bir cismin tamlaması, [[p-adic-integers|$p$-adik tam sayılar]] ve bir kök için Hensel lemması. @sec:lcmp-laurent kısmındaki bir açıklama Kısım 11.9'u da kullanır. A7'den Bölüm 10'un [[discrete-valuation-ring|ayrık değerleme halkaları]] ve Bölüm 8'in [[adic-completion|adik tamlaması]] gerekir. G1'den [[locally-compact|yerel kompakt]] uzaylar (Bölüm 5) ve [[topological-group|topolojik gruplar]] gerekir.

Bu bölümde $K$ bir [[valued-field|değerlemeli cisimdir]], yani bir $\lvert x \rvert$ [[absolute-value-on-field|mutlak değeri]] olan bir cisimdir. Arşimetçi değilse $\mathcal{O}_K$, $\lvert x \rvert \leq 1$ olan $x$'lerin halkasıdır, $\mathfrak{m}_K$ onun maksimal idealidir, yani $\lvert x \rvert < 1$ olan $x$'lerin kümesidir ve $k = \mathcal{O}_K/\mathfrak{m}_K$ [[residue-field-valued|kalan sınıfı cismidir]]. $x \neq 0$ olan $\lvert x \rvert$ değerlerinin grubu için $\lvert K^\times \rvert$ yazarız; bu, pozitif gerçek sayıların bir alt grubudur. $\lvert K^\times \rvert$, 1'den küçük tek bir sayıyla üretiliyorsa $K$'nin bir *ayrık değerlemesi* vardır. Mutlak değeri bu sayı olan bir $\pi$ elemanı bir [[uniformizer|yerel üreteçtir]] ve $v_K(x) = n$, $\lvert x \rvert = \lvert \pi \rvert^n$ demektir. $v_K(0) = \infty$ koyarız.
