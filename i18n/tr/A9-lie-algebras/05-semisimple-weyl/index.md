---
title: "Yarı basit cebirler ve Weyl'in tam indirgenebilirlik teoremi"
source: content/A9-lie-algebras/05-semisimple-weyl/index.md
source_hash: "7ec381e6"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathfrak{sl}_2$'nin Bölüm 2'deki her $V(m)$ modülü üzerinde $h$ elemanı köşegen bir matrisle, $e$ ise nilpotent bir matrisle etki eder (@fig:ssla-opening). Matrisler modüle bağlıdır, ama iki tür bağlı değildir. Ayrıca $\mathfrak{sl}_2$'nin $\mathbb{C}$ üzerinde sonlu boyutlu her modülü $V(m)$ modüllerine ayrılır (@prop:sltw-complete-reducibility).

::: figure fig:ssla-opening {fig=a9-ssla-opening width=0.8}
$h$ ve $e$'nin $V(3)$ üzerinde $v_0, v_1, v_2, v_3$ tabanındaki matrisleri. $h$'nin matrisi köşegendir. $e$'nin matrisinin sıfırdan farklı üç elemanı köşegenin yukarısındadır, dolayısıyla orada $e^4 = 0$'dır.
:::

Bu bölüm iki olgunun da $\mathbb{C}$ üzerindeki her yarı basit Lie cebiri için geçerli olduğunu gösterir. Her eleman, yarı basit bir parça ile nilpotent bir parçanın toplamıdır ve sonlu boyutlu her modül bu toplama uyar. Böyle her modül, indirgenemez modüllerin bir direkt toplamıdır. Bu ikinci olgu Weyl teoremidir ve ispatı tek bir operatörü, Casimir elemanını kullanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yarı basit bir Lie cebirinin bir elemanının soyut Jordan ayrışımını bulmak;
- bir tabanın bir iz formu altındaki dual tabanını ve bir modülün Casimir elemanını hesaplamak;
- Casimir elemanının etkiyle değişmeli olduğunu ispatlamak ve indirgenemez bir modül üzerinde hangi sayıyla etki ettiğini bulmak;
- Weyl teoremini önce koboyutu $1$ olan bir alt modül için, sonra her alt modül için ispatlamak;
- bir temsilin yarı basit parçaları yarı basit parçalara, nilpotent parçaları nilpotent parçalara taşıdığını göstermek;
- Whitehead'in birinci lemmasını ispatlamak ve $\mathfrak{sl}_2$'nin bir modülünü izotipik bileşenlerine ayırmak;
- teoremin bir varsayımı eksik olduğunda tümleyeni olmayan modüller vermek.

## Ön koşullar

Bölüm 1'den [[lie-module|modüller]], [[irreducible-lie-module|indirgenemez modüller]] ve [[lie-derivation|türetmeler]] gerekir. Bölüm 2'den $\mathfrak{sl}_2$'nin, aşağıda hatırlattığımız $V(m)$ modülleri gerekir. Bölüm 3'ten [[semisimple-lie-algebra|yarı basit Lie cebirleri]] gerekir. Bölüm 4'ten [[trace-form|iz formu]], [[killing-form|Killing formu]], Cartan'ın iki ölçütü ve yarı basit bir cebirin bütün türetmelerinin iç türetme olduğunu söyleyen teorem gerekir. A2'den dual tabanlar (Bölüm 3) ve [[jordan-chevalley-decomposition|Jordan-Chevalley ayrışımı]] (Bölüm 5) gerekir. A6'dan [[semisimple-module|yarı basit modüller]] ve [[schur-lemma|Schur lemması]] (Bölüm 10) gerekir.

## Gösterim kuralları

Tersini söylemedikçe her Lie cebiri ve her modül sonlu boyutludur. Ana sonuçlarda cisim $\mathbb{C}$'dir ve her ifade kendi cismini belirtir. $L$ bir modül üzerinde $0$ olarak etki ettiğinde modüle aşikâr denir. $V$'nin bir $W$ alt modülünün tümleyeni her zaman $V = W \oplus U$ olan bir $U$ alt modülüdür.

$m \ge 0$ için $\mathfrak{sl}_2$'nin $V(m)$ modülünün tabanı, $v_i = f^iv_0/i!$ olmak üzere $v_0, \dots, v_m$'dir ve
$$ hv_i = (m - 2i)v_i, \qquad ev_i = (m - i + 1)v_{i-1}, \qquad fv_i = (i + 1)v_{i+1}, $$ {#eq:ssla-vm}
olur; burada $v_{-1} = v_{m+1} = 0$'dır. @thm:sltw-classification gereğince bu modüller indirgenemezdir ve $\mathbb{C}$ üzerinde sonlu boyutlu her indirgenemez $\mathfrak{sl}_2$-modülü bunlardan birine ve yalnız birine izomorftur. $V(0)$ modülü $\mathbb{C}$ aşikâr modülüdür, $V(1)$ modülü $\mathbb{C}^2$'dir, $V(2)$ ise adjoint modüldür.
