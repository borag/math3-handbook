---
title: "Daha zayıf tip teorileri"
source: content/F7-type-theory/13-strength/05-tstr-weak.md
source_hash: "7f42b58a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

@fig:tstr-opening içindeki merdivenin Lean'den aşağısında, daha az evreni olan, impredikatif `Prop` içermeyen ya da hiç evreni olmayan tip teorileri bulunur. Bu kısım bunlardan bazılarını yerleştirir ve Aczel'in bir küme teorisini bir tip teorisinde yorumlamasını ifade eder.

## Evrensiz tip teorisi

Martin-Löf tip teorisinde Π-tipleri, Σ-tipleri, toplamlar, özdeşlik tipleri, doğal sayılar, birim tip ve boş tip vardır [@martinlof1984]. Peano aritmetiğinin sezgici biçimi olan Heyting aritmetiği, Peano'nun dördüncü aksiyomu dışında, önermeleri tip olarak okumayla bu teoride yorumlanır. Bu okuma $\forall$ niceleyicisini Π, $\exists$ niceleyicisini Σ, $\vee$ bağlacını bir toplam, $=$ işaretini de bir özdeşlik tipi olarak alır. Bir tümevarım aksiyomu, `Nat` özyineleyicisine dönüşür ve bunun motifi bir tip ailesidir. Smith, hiç evreni olmayan teorinin dördüncü aksiyom olan $\neg(0 = n + 1)$'i ispatlamadığını gösterdi [@smith1988]. Bir $U$ evreni olduğunda, $n$ üzerinde özyineleme $U$ içinde bir tip ailesi tanımlar: bu aile $0$'da birim tip, $n + 1$'de $\bot$'dır. Bu durumda $0 = n + 1$ ispatı birim tipin elemanını $\bot$'a taşır. Bu yüzden yorum için bir evrene ya da yeni bir kural olarak dördüncü aksiyoma ihtiyaç vardır.

Bir evren daha fazla güç katar. $U$ üzerindeki W-tipleri, dalları herhangi bir küçük tiple indislenen iyi temelli ağaçlar verir. $U$ ve W-tipleriyle teori, ikinci mertebeden aritmetiğin güçlü bir klasik alt sisteminin, yani $\Delta^1_2$ kavraması ve bar tümevarımı olan alt sistemin tutarlılığını ispatlar [@griffor1994]. Bu teorilerin hepsi predikatiftir: hiçbir tip, kendisini içeren bir evren üzerinde niceleme yapmaz. F13 bunları ordinallerle ölçer. Lean'in impredikatif `Prop`'u vardır ve F sistemi bunun zaten güçlü olduğunu göstermiştir (@thm:girsn-unprovable).

## Aczel'in kümeleri

Aczel, bir yapıcı küme teorisini, bir $U$ evreni ve W-tipleri olan Martin-Löf tip teorisinde yorumladı [@aczel1978]. Bir küme iyi temelli bir ağaçtır: $U$ içinde dallardan oluşan bir $A$ tipi ve her dal için onun altında bir küme. Kümelerin tipi, @def:indt-w-type tanımındaki W-tipidir:
$$ V = \mathrm{W}_{A : U}\,A , \qquad \mathrm{sup}\,A\,f : V \quad \text{şunlar için: } A : U \text{ ve } f : A \to V . $$ {#eq:tstr-aczel-v}
Kümelerin eşitliği, iki ağaç üzerinde özyinelemeyle tanımlanır. $\mathrm{sup}\,A\,f$ ve $\mathrm{sup}\,B\,g$ kümeleri, her $f\,a$ bir $g\,b$'ye ve her $g\,b$ bir $f\,a$'ya eşit olduğunda eşittir. $x$ bir $g\,b$'ye eşit olduğunda $x \in \mathrm{sup}\,B\,g$ olur. @fig:tstr-aczel üç kümeyi gösteriyor.

::: figure fig:tstr-aczel {fig=f7-tstr-aczel width=1.0}
Aczel yorumunda iyi temelli ağaçlar olarak kümeler. Boş küme, dalı olmayan bir kök olan $\mathrm{sup}\,\bot\,f$'dir. $\{\emptyset\}$ kümesinin birim tiple indislenmiş ve boş kümeye giden tek bir dalı vardır. $\{\emptyset, \{\emptyset\}\}$ kümesinin `Bool` ile indislenmiş iki dalı vardır. Dalların sırası önemli değildir ve tekrarlanan bir dal eşit bir küme verir.
:::

::: theorem thm:tstr-aczel (Aczel yorumu) {lean="none: the constructive set theory CZF and its interpretation in type theory are not defined in Lean"}
Yukarıdaki eşitlik ve üyelikle, yapıcı küme teorisi CZF'nin her aksiyomu $V$ içinde geçerlidir. Böylece CZF, bir evreni ve W-tipleri olan Martin-Löf tip teorisine göre göreli tutarlıdır.
:::

Teorem ispatsız verilmiştir. CZF, sezgici mantık üzerine kurulu bir küme teorisidir. Kuvvet kümesi aksiyomu yoktur ve ayırma aksiyomu, niceleyicileri kümelerle sınırlı formüllerle kısıtlıdır. @thm:tstr-werner içindeki Werner kodlaması, $U$ yerine `Type` konan aynı ağaçtır. Bu durumda impredikatif `Prop` kuvvet kümesini verir; üçüncü hâlin olmazlığı ile TTDA ve TTCA ise ZFC'nin geri kalanını verir.

::: check chk:tstr-weak
1. @eq:tstr-aczel-v içinde $A$ neden herhangi bir tip değil de $U$ içinde olmalıdır?
2. Herhangi iki $f, g : \bot \to V$ fonksiyonu için $\mathrm{sup}\,\bot\,f$ neden $\mathrm{sup}\,\bot\,g$'ye eşittir?
:::
