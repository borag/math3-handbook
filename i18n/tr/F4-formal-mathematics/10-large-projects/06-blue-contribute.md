---
title: Bir projede yer almak
source: content/F4-formal-mathematics/10-large-projects/06-blue-contribute.md
source_hash: "1270f7f8"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu bölümün projeleri, Lean'e yeni başlamış kişilerden iş aldı. Blueprint bunu mümkün kılar: işi, yeni gelen birinin tek tek alabileceği düğümlere böler. Bu kısım, tek bir düğümün seçilmesinden birleştirilmesine kadar izlediği yolu gösterir. @fig:blue-contribute içindeki resim bu yolu gösterir.

## Bir düğümden birleştirmeye

Önce Lean kodunu değil, blueprint'i okuyun. Hazır olan ve üzerinde kimsenin çalışmadığı bir düğüm bulun. Düğümün önermesini, kullandığı düğümleri ve kâğıt üzerindeki ispatını okuyun. Kâğıt üzerindeki ispatı anlamazsanız Lean'de de anlamazsınız. Bu yüzden başka bir düğüm seçin ya da sorun.

Sonra düğümü üstlenin. Her proje bunun nerede yapılacağını söyler: Zulip akışında, deposunun bir issue'sunda ya da bir görev listesinde. Üstlenme, başkalarına düğüm üzerinde çalıştığınızı bildirir, böylece iki kişi aynı işi yapmaz. Birçok proje, haber gelmeden birkaç hafta geçince üstlenmeyi kaldırır.

::: figure fig:blue-contribute {fig=f4-blue-contribute width=1.0}
Bir düğümün üstlenilmesinden birleştirilmesine kadar izlediği yol. Mavi adımlar sizindir. Gri adımları başkaları yapar: projenin bakımcıları ve otomatik kontrolleri. İncelemeden geriye dönen bir ok, kodu değiştirip yeniden gönderdiğiniz anlamına gelir.
:::

Şimdi işi, deponun kendi kopyanızdaki bir dalda yapın:

1. Depoyu çatallayın (fork), çatalınızı klonlayın ve düğüm için bir dal oluşturun.
2. Mathlib'i kendiniz derlememek için, Bölüm 1'deki gibi `lake exe cache get` ile derlenmiş Mathlib'i alın.
3. Düğümün önermesini bulun. Çoğu projede önerme Lean'de zaten vardır ve ispatı `sorry`'dir. Yoksa önce önermeyi yazın.
4. `sorry`'nin yerine bir ispat yazın. Kullandığınız düğümler için blueprint'in verdiği adları kullanın.
5. `lake build` çalıştırın. Hata vermemeli ve düğümünüzde bir bildirimin `sorry` kullandığına dair uyarı vermemelidir. Düğümünüzü @def:ide-sorry tanımındaki gibi `#print axioms` ile kontrol edin: `sorryAx` listede olmamalıdır.
6. Dalı gönderin ve bir pull request açın. Hangi düğümü ispatladığını yazın.

Proje bundan sonra pull request'iniz üzerinde kontrollerini çalıştırır ve bir bakımcı onu okur. İnceleme çoğu zaman değişiklik ister: daha iyi bir ad, daha kısa bir ispat ya da Mathlib'e gitmesi gereken bir lemma. Değişiklikleri yapın ve yeniden gönderin. Pull request birleştirildiğinde blueprint, düğümünüzün ispatında `\leanok` işaretini alır. Bazı projeler işareti elle ekler, bazıları otomatik ekler.

## Başkalarıyla nasıl çalışılır

Çok kişilik bir proje yalnızca herkes başkalarının işini kolaylaştırırsa işler. Birkaç kural yardımcı olur.

- Bir seferde tek düğüm alın. İlki birleştirilince bir sonrakini üstlenin.
- Bırakırsanız bunu söyleyin ve üstlenmenizi kaldırın. Yaptığınız işi gönderin, çünkü bir ispatın bir kısmı sonraki kişiye yardımcı olabilir.
- Başkalarının kullandığı bir önermeyi önce sormadan değiştirmeyin. Değişen bir önerme, onu kullanan bütün düğümlerin ispatlarını bozabilir.
- Her pull request'i küçük tutun. Bir düğüm ya da bir düğüm için birkaç küçük lemma incelenmesi kolaydır. Büyük bir pull request uzun süre bekler.
- Mathlib'in adlarını ve stilini izleyin. Çoğu proje, lemmalarının sonunda Mathlib'e gitmesini ister.
- Kâğıt üzerindeki ispatın bir adımı yanlış ya da çok büyükse bunu Zulip akışında söyleyin. Blueprint değişir. PFR projesinde Lean'deki çalışma, kâğıttaki bir işaret hatasını bu yolla buldu.

Mathlib de blueprint olmadan aynı biçimde çalışır. Bakımcıları her pull request'i inceler ve ad ile stil kuralları yazılıdır. Bir projeye yapılan ilk katkı, Mathlib'e katkı yapmadan önce bu kuralları öğrenmenin iyi bir yoludur.

::: check chk:blue-contribute
1. Neden Lean kodundan önce blueprint'i okumalısınız?
2. Düğümünüz hatasız derleniyor ama `lake build`, `sorry` kullandığına dair uyarı veriyor. Sonra neyi kontrol edersiniz?
3. İki küçük pull request açmak neden bir büyük pull request açmaktan daha iyidir?
:::
