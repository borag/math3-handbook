---
title: Notlar
source: content/S23-vectors-and-complex-numbers/07-complex-plane/notes.md
source_hash: "b6e340fa"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Caspar Wessel, 1745'te Norveç'te doğdu. Danimarka Kraliyet Akademisi için Danimarka'nın haritalama çalışmasında görev yapan bir haritacıydı. 1796'ya kadar bu çalışmayı bitirdi ve ülkenin ilk doğru haritasını çizdi [@oconnor2000e]. Haritacılık çalışması onu düzlemde yönler üzerine bir yazıya götürdü. Yazı 10 Mart 1797'de Danimarka Kraliyet Akademisi'ne sunuldu ve 1799'da yayımlandı. Karmaşık sayılara ilk kez geometrik bir anlam verdi. Tarihçi Michael Crowe'a göre Wessel, vektörleri toplayan ilk kişiydi [@oconnor2000e].

Yazıyı neredeyse kimse fark etmedi. Jean-Robert Argand aynı resmi 1806'da, Carl Friedrich Gauss ise 1831'de yeniden buldu. Wessel'in yazısına ancak 1895'te Juel dikkat çekti ve 1897'de bir Fransızca çeviri çıktı [@oconnor2000e]. Birçok kitap karmaşık düzleme hâlâ [Argand diyagramı]{.idx} ya da Gauss düzlemi der.

## Buradan nereye

Bölüm 8, $z$ noktasının yönünü bir açıyla, yani argümanla ölçer ve $z = |z|(\cos\theta + i\sin\theta)$ yazar. Bu durumda bu bölümdeki $|zw| = |z|\,|w|$ kuralının açılar için bir eşi vardır ve her çarpma, Kısım 4'te $i$ için gördüğümüz gibi, bir dönme ve bir uzatma olur. Bölüm 10, $z^n = 1$ denkleminin çözümlerini $|z| = 1$ çemberi üzerine düzgün bir çokgenin köşeleri olarak yerleştirir. Bölüm 11 ise derecesi en az 1 olan her polinomun bir karmaşık kökü olduğunu ispatlamak için düzlemdeki çemberleri kullanır.

Üniversitede aynı resim, $z$'nin fonksiyonlarının düzlemin dönüşümleri olarak görüldüğü karmaşık analizin başlangıcıdır. Üçgen eşitsizliği ve $|z - w|$ uzaklığı, $\mathbb{C}$'yi bir metrik uzay yapar. Bu kitabın Lean kütüphanesinde $z$'nin modülü, norm olarak, $\lVert z \rVert$ biçiminde yazılır.

## Başka kitaplar

Needham [@needham2023, Bölüm 1], karmaşık sayıların geometrisini birçok resimle kurar ve çok daha ileri gider. Nahin [@nahin2010, Bölüm 3], Wessel, Argand ve Gauss'un resmi nasıl bulduğunu anlatır. Andreescu ve Andrica [@andreescu2005, Bölüm 3], karmaşık sayıların geometrideki uygulamalarına dair yarışma düzeyinde birçok problem içerir.
