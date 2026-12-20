---
title: "Sekuent hesabı ve kesme elemesi"
source: content/F7-type-theory/04-cut-elimination/index.md
source_hash: "e354a2ef"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 3, doğal çıkarımın her türetiminin bir normal biçime getirilebileceğini ispatladı ve normal biçimlerden alt formül özelliğini, tutarlılığı ve disjonksiyon özelliğini çıkardı. Bu bölüm aynı olguları başka bir hesapta, Gentzen'in sekuent hesabında ispatlar. $\Gamma \Rightarrow C$ sekuenti, $\Gamma$ içindeki formüllerin $C$'yi verdiğini söyler. Hesabın her kuralı bir bağlacı, okun sağında ya da solunda getirir. Öncüllerinde sonucunda bulunmayan bir formül bulunabilen tek kural kesmedir. Gentzen'in Hauptsatz'ı kesmenin gerekmediğini söyler. @fig:cutel-opening, kesme içeren bir türetimi ve Hauptsatz'ın ispatının ondan ürettiği kesmesiz türetimi gösterir.

::: figure fig:cutel-opening {fig=f7-cutel-opening width=1.0}
Tek bir sekuent, iki türetim. Solda, Bölüm 3'ün $\lambda x{:}p \wedge q.\operatorname{fst} \langle \operatorname{snd} x, \operatorname{fst} x \rangle$ ispat teriminden yapılmış, $q \wedge p$ üzerinde kesme içeren bir $p \wedge q \Rightarrow q$ türetimi; kesme ve üstündeki $q \wedge p$ için iki kural işaretlidir. Sağda, @alg:cutel-eliminate algoritmasının programının ondan ürettiği kesmesiz türetim. Ağaçların altındaki sayılar boyutlarıdır: $8$ ve $2$ kural.
:::

Aşağıdan yukarıya okunduğunda, kesmesiz bir kural bir ispat aramasının adımıdır ve aramadaki her formül, aramanın başladığı formülün bir parçasıdır. Bu, sekuent hesabını karar yöntemleri için doğal bir yer yapar ve bölüm iki karar yöntemiyle biter. Dyckhoff'un G4ip hesabı, aramanın döngüye girmemesi için solda bir koşullu önerme kuralını değiştirir. Sağda birden fazla formül bulunan klasik LK hesabı ise klasik totolojilere hiç geri dönmeden karar verir. `examples/F7/seq` Go paketi türetimleri denetler, ispat terimlerini türetimlere ve geri çevirir, kesmeleri bir iz ile kaldırır, sekuentleri G4ip ile ispatlar ve çürütür, ara formülleri türetimlerden okur ve LK'yi çalıştırır; böylece metnin her örneği yeniden çalıştırılabilir. Lean'in `itauto` taktiği G4ip'in bir gerçekleştirimidir ve onu programın yanında kullanırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- LJ hesabında sekuentleri türetmek ve bir türetimi kural kural denetlemek;
- zayıflatmanın ve daraltmanın kabul edilebilir olduğunu ispatlamak ve terslenme lemmalarını kullanmak;
- doğal çıkarım ile sekuent hesabı arasında çeviri yapmak ve bir kesmeyi dolambaç olarak görmek;
- Hauptsatz'ı kesme formülü ile öncüllerin yükseklikleri üzerinde tümevarımla ispatlamak ve kesmeler kaldırıldığında bir türetimin boyutunun nasıl büyüyebileceğini söylemek;
- kesmesiz türetimlerden alt formül özelliğini, tutarlılığı, disjonksiyon özelliğini, karar verilebilirliği ve Craig interpolasyonunu çıkarmak;
- Dyckhoff'un G4ip ispatlayıcısını ve klasik LK ispatlayıcısını çalıştırmak, türetimlerini ve başarısız dallarını okumak.

## Ön koşullar

Bölüm 3'ü bilmeniz gerekir: ispat terimleri (@def:cuho-proof-term) ve Curry-Howard eşlemesi (@thm:cuho-curry-howard), dolambaçlar ve normal terimler (@def:cuho-detour) ve türetimi olmayan sekuentleri çürüten @sec:cuho-kripke içindeki Kripke modelleri. Bölüm 2'den yerine koyma lemmasını (@prop:stlc-substitution) bilmeniz gerekir. F2'den doğal çıkarımı (@def:pnd-rule, @def:pnd-intuitionistic), [[subformula|alt formülleri]] (@def:plf-subformula), doğruluk atamalarını (@def:plf-truth-assignment) ve König lemmasını (@thm:psc-konig) bilmeniz gerekir. @sec:cutel-g4ip, sonsuz azalan zinciri olmayan sıralamaları kullanır ve onlar hakkında gereken tek olguyu ispatlar.
