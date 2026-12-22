---
title: "Notlar"
source: content/C5-data-analysis/10-random-projections/notes.md
source_hash: "e6113308"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

W. Johnson ve J. Lindenstrauss lemmayı 1984'te, Lipschitz dönüşümlerinin genişletilmesi üzerine bir sorunun bir adımı olarak ispatladı [@johnson1984]. Onların dönüşümü, rastgele bir alt uzay üzerine ortogonal izdüşümün ölçeklenmiş hâliydi ve sabitleri açık değildi. P. Frankl ve H. Maehara 1988'de, açık bir satır sayısı içeren daha kısa bir ispat verdi [@frankl1988]. W. Hoeffding'in sınırlı değişkenlerin toplamları için eşitsizliği 1963 tarihlidir [@hoeffding1963].

P. Indyk ve R. Motwani 1998'de Gauss matrislerini kullandı ve lemmayı yaklaşık en yakın komşu aramalarının bir aracı yaptı [@indyk1998]. S. Dasgupta ve A. Gupta 2003'te rastgele bir alt uzay için, @thm:jll-lemma teoreminin sabitini içeren, temel düzeyde bir ispat verdi [@dasgupta2003]. Bu bölümün Gauss ispatı da aynı sabiti verir. Aynı yıl D. Achlioptas işaretlerin ve seyrek işaretlerin de işe yaradığını gösterdi [@achlioptas2003]; N. Ailon ve B. Chazelle hızlı dönüşümü tanıttı [@ailon2009].

T. Sarlós 2006'da lemmayı alt uzayların bütününe uyguladı ve en küçük kareler ile düşük rank problemlerini taslaklar üzerinde çözdü [@sarlos2006]. K. Larsen ve J. Nelson 2017'de, lemmanın satır sayısının, doğrusal olsun ya da olmasın her dönüşüm için, sabit bir çarpan farkıyla olabilecek en küçük sayı olduğunu gösterdi [@larsen2017].

## Buradan nereye

Çekirdek yöntemleri üzerine olan bölüm, bir çekirdeğe rastgele özniteliklerin iç çarpımlarıyla yaklaşır. C26 Rastgele Sayısal Doğrusal Cebir cildi, @sec:jll-sketch kısmındaki taslakları geliştirir: hızlı ve seyrek gömmeler, satırların örneklenmesi ve düşük ranklı yaklaşım için taslaklar. P3 Olasılık Teorisi cildi, bu bölümün kuyruk sınırlarının başlattığı ölçünün yoğunlaşmasını ele alır.

## Başka kitaplar

R. Vershynin [@vershynin2018] alt Gauss değişkenlerin, ağların ve rastgele matrislerin teorisini, Gordon teoremiyle ve veri bilimindeki birçok kullanımıyla kurar. A. Blum, J. Hopcroft ve R. Kannan [@blumhopcroftkannan2020] lemmayı ve rastgele bir vektörün uzunluğunun yoğunlaşmasını yüksek boyutlar üzerine kısa bir bölümde ispatlar. N. Halko, P. Martinsson ve J. Tropp'un derlemesi [@halko2011], rastgele düşük ranklı yaklaşım için standart kaynaktır.
