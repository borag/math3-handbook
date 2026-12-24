---
title: Birbirini götüren işaretler
source: content/G9-differential-topology/04-oriented-intersection/01-oint-opening.md
source_hash: "3dc97071"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir parite, bir sayının büyük bölümünü unutur. @fig:oint-opening içindeki kesişmelerin sayısı solda $2$, sağda $3$'tür ve Bölüm 3 yalnızca “çift” ile “tek” bilgisini tutar. Bu kısım, bir işaretin ne kattığını küçük örneklerle gösterir.

## Bir doğru ve bir eğri

Düzlemdeki kapalı bir $X$ eğrisi $(x(t), y(t))$ noktalarından geçsin ve $Z$, $x = 0$ doğrusu olsun. Her kesişmede $x'(t) \neq 0$ olduğunu varsayalım. Bir kesişmeye, $x$ orada artıyorsa $+1$, $x$ azalıyorsa $-1$ işaretini verin. $X$ boyunca birbirini izleyen iki kesişme arasında $x$ fonksiyonu işaretini korur, bu yüzden bu iki kesişmenin işaretleri farklıdır. Eğri kapanır, bu yüzden $+1$ ve $-1$ işaretleri eşit sayıda ortaya çıkar. Düzlemdeki her kapalı eğri için toplam $0$'dır.

$\mathbb{R}^2/\mathbb{Z}^2$ simidi üzerinde $Z$, $x = 0$ meridyeni olsun. Kapalı bir eğriyi izleyin ve $x$'in sıçramak yerine $1$'in ötesine büyümesine izin verin. $+1$ işaretli bir kesişme şimdi $x$'i bir sonraki tam sayının öbür yanına geçirir, $-1$ işaretli bir kesişme ise onu geri getirir. Demek ki işaretlerin toplamı, eğrinin $x$ yönündeki tur sayısıdır. Bu toplam herhangi bir tam sayı olabilir ve bir büküm onu değiştirmez. Bölüm 3'teki parite, bunun yalnızca $2$ modülüne göre kalanıdır: iki tur atan bir eğri ile hiç tur atmayan bir eğri arasındaki farkı göremez.

## Aynı türden üç tam sayı

*Bir vektör alanı.* Noktalar ve oklar için karmaşık sayılar kullanarak $v(z) = z^2$ düzlem alanını alın. $z$ birim çemberin çevresini bir kez dolandığında $v(z)$ oku iki kez döner. Şimdi alanı, küçük bir $\varepsilon > 0$ ile $v(z) = z^2 - \varepsilon$ olarak değiştirin. Birim çember üzerinde bu küçük bir değişikliktir ve oklar yine iki kez döner. Bir tane olan sıfır, $\pm \sqrt{\varepsilon}$ ile verilen iki sıfıra dönüşmüştür ve bunların her birinin yakınında oklar bir kez döner. $v(x, y) = (x^2 - \varepsilon, y)$ alanı için birim çember üzerindeki oklar tam bir dönüş yapmaz. Yine iki sıfır vardır ve bunların dönüşleri $+1$ ve $-1$'dir. $\varepsilon < 0$ için bu alanın hiç sıfırı yoktur.

*Bir dönüşüm.* Birim çemberin $z \mapsto z^2$ dönüşümü her noktayı iki kez örter ve her iki seferde de bunu pozitif yönde yapar. İleri, geri ve yeniden ileri giden bir dönüşüm bazı noktaları üç kez örter. Negatif yöndeki bir örtme $-1$ sayılırsa toplam bütün noktalar için aynıdır. Bu, dönüşümün derecesidir.

*Bir eğri çifti.* Uzaydaki iki kapalı eğri genel olarak kesişmez. Ama bunlardan biri, belki kendisiyle kesişmeleri olan bir diski sınırlar ve öbür eğri bu diskin içinden geçer. Geçişleri işaretleriyle sayın. Kısım 4.8, toplamın diske bağlı olmadığını ve iki eğri üzerinde bir integral olduğunu ispatlar.

Üç durumun hepsinde bir denklemin, her biri bir işaret taşıyan sonlu sayıda çözümü vardır. Veriler hareket ettiğinde çözümler, zıt işaretli çiftler hâlinde ortaya çıkar ve kaybolur. Bu yüzden toplam aynı kalır. Sonraki iki kısım bunu her manifold için kesinleştirir.

## İşaretlerin bedeli

İşaretler yönlendirme gerektirir. Düzlemde “soldan sağa” dedik ve bu, $Z$ için bir yön ve düzlem için bir yönlendirme gerektirir. Bir kesişmeyi bir Möbius şeridinin öz eğrisi boyunca bir kez taşıyın; sol ile sağ yer değiştirir. Demek ki orada elimizde yalnızca parite vardır. Aynı türden bir tam sayı bir durumda geri gelir: $M$ üzerindeki bir vektör alanının bir sıfırında nokta ve ok aynı $T_pM$ teğet uzayında yaşar. Yönlendirmedeki bir değişiklik her ikisini de değiştirir ve işaret aynı kalır. Aşağıdaki @thm:oint-poincare-hopf teoreminin, yönlendirilmiş olsun ya da olmasın, her kapalı manifold için geçerli olmasının nedeni budur.

::: check chk:oint-opening
1. Orijini çıkarılmış düzlemdeki kapalı bir eğri pozitif $x$ eksenini beş kez keser: dört kez yukarı doğru, bir kez aşağı doğru. Eğri orijinin çevresini kaç kez dolanır?
2. Bölüm 3'teki parite, $z^2$ ve $(x^2, y)$ alanlarını $0$ yakınında birbirinden ayırt edebilir mi? Dönüş sayısı ayırt edebilir mi?
3. $z^2 - \varepsilon$ alanının, pozitif ya da negatif, her küçük $\varepsilon \neq 0$ için iki sıfırı vardır. $(x^2 - \varepsilon, y)$ alanının ise $\varepsilon < 0$ için hiç sıfırı yoktur. Bu, değişmeyen bir sayımla neden çelişmez?
:::
