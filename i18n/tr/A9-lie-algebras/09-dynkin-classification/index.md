---
title: "Dynkin diyagramları ve sınıflandırma"
source: content/A9-lie-algebras/09-dynkin-classification/index.md
source_hash: "108846c8"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kaç basit Lie cebiri vardır? Sonsuz sayıda, ama listeleri kısadır. Listede dört sonsuz seri vardır ve bunları zaten biliyoruz: izi $0$ olan matrisler ve simetrik ya da alterne bir formu koruyan matrisler. Bunların dışında tam olarak beş cebir daha vardır. Listedeki her cebiri küçük bir çizge betimler ve @fig:dynk-opening bu çizgelerin hepsini gösterir.

::: figure fig:dynk-opening {fig=a9-dynk-opening width=1}
Bağlantılı Dynkin diyagramları: solda dört seri, sağda beş ayrı diyagram. Köşeler Bourbaki'deki gibi numaralanmıştır. Bir ok, kısa olan köke doğru gösterir.
:::

Bu bölüm listenin tam olduğunu ispatlar. Önce bir kök sisteminin tabanı bir tam sayı matrisine, matris de bir çizgeye dönüşür. Sonra düzlem geometrisi ve tek bir eşitsizlik, geriye yalnızca dokuz çizge tipi bırakır. Sonunda çizgelerden cebirlere geri döneriz. Bu adım için, ispatsız ifade ettiğimiz bir Serre teoremine ihtiyacımız vardır. Sonuç, bu cildin dönüm noktasıdır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir tabanın Cartan matrisini ve Dynkin diyagramını yazmak ve birini ötekinden okumak;
- Cartan matrisinin kök sistemini belirlediğini ispatlamak;
- her bağlantılı Dynkin diyagramının $A_n$, $B_n$, $C_n$, $D_n$, $E_6$, $E_7$, $E_8$, $F_4$ ve $G_2$ tiplerinden birinde olduğunu ispatlamak;
- $F_4$, $E_8$, $E_7$ ve $E_6$ kök sistemlerini koordinatlarla kurmak ve en yüksek kökleri bulmak;
- bir Cartan matrisinin Serre bağıntılarını yazmak ve Serre teoreminin ne ileri sürdüğünü söylemek;
- basit Lie cebirlerinin sınıflandırılmasını ifade etmek ve bu kitabın, ispatının hangi adımlarını atladığını söylemek;
- küçük ranklı klasik cebirler arasındaki izomorfizmaları açıklamak;
- sadaklarla ilgili bir problemde A, D ve E tiplerinin diyagramlarını tanımak.

## Ön koşullar

Bölüm 7'den [[root-system|kök sistemleri]], [[root-system-base|tabanlar]], kök dizileri (@prop:rsys-strings), pozitif köklerin kuruluşu (@prop:rsys-add-simple), [[irreducible-root-system|indirgenemez kök sistemleri]] ve klasik örnekler (@prop:rsys-classical) gerekir. Bölüm 6'dan kök uzayları, bunların içindeki $\mathfrak{sl}_2$ kopyaları ve [[cartan-subalgebra|Cartan alt cebirleri]] hakkındaki teorem (@thm:rtsp-conjugacy) gerekir. Kısım 9.7, bu bölüme dayanmayan Bölüm 10'daki serbest Lie cebirini (@def:pbw-free) kullanır. A1'den [[positive-definite|pozitif tanımlı]] matrisler (Bölüm 12) gerekir. Kısım 9.9, A6'daki [[quiver|sadaklardan]] (Bölüm 1) söz eder.

## Gösterim kuralları

Bölüm 7'deki gibi $\Phi$, bir $E$ Öklid uzayındaki bir kök sistemidir ve $\langle v, \alpha \rangle = 2(v, \alpha)/(\alpha, \alpha)$, $v$'ye göre doğrusaldır. Bir $\Delta$ tabanı, elemanlarının bir $\alpha_1, \dots, \alpha_n$ sırasıyla birlikte gelir ve $n$ ranktır. Metin başka türlü söylemedikçe bütün Lie cebirleri sonlu boyutludur. Her tipin basit köklerini Bourbaki'nin yaptığı gibi numaralarız [@bourbaki1968]. $B_n$, $C_n$, $D_n$'de bu, @prop:rsys-classical önermesindeki sıradır ve $G_2$'de $\alpha_1$ kökü kısadır.
