---
title: Notlar
source: content/S12-geometry-and-transformations/10-distance-in-the-plane/notes.md
source_hash: "79f2310e"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Bir noktayı iki sayıyla adlandırma fikri eskidir. Apollonius gibi Yunan yazarlar eğrileri sabit doğrulardan ölçülen uzunluklarla tanımladı [@stillwell2010]. Ama bu bölümdeki yöntem, yani bir şekli denkleme çeviren yöntem, 1630'lu yıllarda Fransa'dan gelir. Pierre de Fermat 1630'lu yıllarda iki bilinmeyen uzunluklu doğrular ve eğriler üzerine yazdı, ama çalışması ancak ölümünden sonra basıldı [@oconnor2002f]. René Descartes *La Géométrie* kitabını 1637'de, *Yöntem Üzerine Konuşma* (*Discours de la méthode*) kitabının eki olarak yayımladı [@oconnor1997d]. “Kartezyen koordinatlar” adı, onun adının Latince biçimi olan Cartesius'tan gelir.

Fermat da Descartes da eksenleri bizim çizdiğimiz gibi çizmedi. Tek bir doğru kullandılar ve ikinci uzunluğu bu doğruya belli bir açıyla ölçtüler. Negatif koordinatlar ve birbirine dik iki eksen daha sonra geldi. Stillwell [@stillwell2010], yeni yöntemin cebiri ve geometriyi nasıl birleştirdiğini, böylece çemberlerle ilgili bir problemin denklemlerle ilgili bir probleme dönüşebildiğini anlatır.

::: note {for=history}
Biliyor musunuz? *La Géométrie* kitabının ilk cümlesi, geometrinin her probleminin bazı doğru parçalarının uzunluklarına indirgenebileceğini söyler. Descartes sonra yöntemini, Yunanlı geometricilerin çözmeden bıraktığı, Pappus'un doğrularla ilgili eski bir problemine uyguladı [@oconnor1997d].
:::

## Buradan nereye

S14, dik açıları sınamak ve eşit uzaklıktaki noktaları bulmak için uzaklıkların karelerini kullanır. S15, $x^2 + y^2 = 13$ çemberiyle karşılaşır ve bu çemberin bir parabolü nerede kestiğini bulur. Bunu yaparken @prop:dist-origin içindeki $\sqrt{x^2 + y^2}$ orijine uzaklığını kullanır. S16, geometri teoremlerini koordinatlarla ve uzaklık formülüyle ispatlar. S23'te $(x_1, y_1)$ noktasından $(x_2, y_2)$ noktasına giden bir vektörün uzunluğu @thm:dist-formula ile verilir ve uzayda bir vektörün uzunluğunda, @thm:dist-space-diagonal içindeki gibi, üç kare bulunur. Trigonometri üzerine daha sonraki bir kitap, $x^2 + y^2 = r^2$ çemberinin noktalarını $(r\cos t, r\sin t)$ biçiminde yazar.

Lean kütüphanesi Mathlib'de bu bölümün düzlemi `EuclideanSpace ℝ (Fin 2)` ile gösterilir. `EuclideanSpace.dist_eq` teoremi, uzaklığın koordinat farklarının karelerinin toplamının karekökü olduğunu söyler. Bu, @thm:dist-formula sonucudur. `midpoint ℝ A B` noktası orta noktadır ve `Metric.sphere C r`, merkezi $C$ ve yarıçapı $r$ olan çemberdir [@mathlib2026]. Mathlib'de `ℝ × ℝ` çarpımı da vardır, ama onun uzaklığı iki farkın büyük olanıdır, bu bölümün uzaklığı değildir.

## Başka kitaplar

Gelfand, Glagoleva ve Kirillov [@gelfand1990], okul öğrencileri için koordinat yöntemi üzerine kısa bir kitap yazdı. Kitapta uzaklıklar, çemberler ve uzaydaki noktalar vardır. Kodaira [@kodaira1996], Japonya'nın 10. sınıfında uzaklık formülünü, orta noktayı ve çemberin denklemini verir. Jacobs [@jacobs2003] kitabında, uzaklık ve orta nokta üzerine çok sayıda problem içeren bir analitik geometri bölümü vardır.
