---
title: "Notlar"
source: content/F8-model-theory/11-morley-theorem/notes.md
source_hash: "dd14b2e1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Łoś 1954'te, sayılabilir dillerde bildiği bütün tam teorilerin dört örüntüden birini gösterdiğini gördü: bütün sonsuz büyüklüklerde kategorik, yalnızca sayılamaz büyüklüklerde kategorik, yalnızca $\aleph_0$'da kategorik ya da hiçbirinde kategorik değil. Başka örüntü olmadığını sanı olarak öne sürdü [@los1954; @kruckman2022]. Aynı yıl Vaught tamlık için testini yayımladı [@vaught1954]. Morley sanıyı 1962 tarihli tezinde ispatladı ve makale 1965'te geldi [@morley1965]. Morley rankı, ω-kararlı teoriler ve asal modeller ile doygun modellerin kullanımı bu çalışmadan gelir [@kruckman2022].

Ehrenfeucht ve Mostowski 1956'da, çok sayıda otomorfizması olan modeller elde etmek için ayırt edilemez dizilerden modeller kurdu [@ehrenfeuchtmostowski1956; @kruckman2022]. Vaught 1961'de sayılabilir modelleri inceledi [@vaught1961]. Morley ile birlikte yazdığı 1962 tarihli makale homojen evrensel modelleri ele alır [@morleyvaught1962].

Bu bölümün ispatı Morley'in ilk ispatı değildir. Güçlü minimal kümeler ve boyutları Marsh'ın 1966 tarihli tezinden gelir. Lachlan'ın yönettiği tezinde Baldwin ve Lachlan, her sayılamaz kardinallerde kategorik teorinin modellerinde böyle bir küme buldu [@baldwinlachlan1971; @kruckman2022]. Lindström model tamlık üzerine teoremini (@exr:mcat-lindstrom) 1964'te yayımladı [@lindstrom1964]. Shelah'ın sayılamaz diller için teoremi 1974'te çıktı [@shelah1974a].

Mathlib'de kategorik teori tanımı `Cardinal.Categorical` adıyla bulunur. Cebirsel kapalı cisimlerin teorisinin her sayılamaz büyüklükte kategorik olduğunun bir ispatı da `FirstOrder.Field.ACF_categorical` adıyla vardır [@mathlib2026].

## Açık sorular

Shelah'ın kategoriklik üzerine sanısı soyut elemanter sınıflar hakkındadır; bunlar, seçilmiş bir alt yapı bağıntısı olan ve birinci mertebeden aksiyomları olması gerekmeyen yapı sınıflarıdır. Sanı, en az bir büyük büyüklükte kategorikliğin bütün büyük büyüklüklerde kategoriklik verdiğini söyler. 24 Eylül 2026'da OpenAI bunun üzerine iki ön baskı yayımladı [@openai2026ea]. Birincisi, Löwenheim-Skolem sayısı üzerindeki her sınır için bir eşikle, ZFC içinde bir ispat öne sürer. İkincisi, süreklilik hipotezi altında, eşiğin beklenen bir değerinin çok küçük olduğunu öne sürer. 27 Aralık 2026'da yalnızca özetlerini okuduk. Ön baskılar hakem incelemesinden geçmemiştir ve biz ifadeye sanı demeyi sürdürüyoruz.

Zilber'in güçlü minimal kümeler üzerine sanısı genel olarak yanlıştır [@hrushovski1993] ve daha çok yapının bulunduğu bazı durumlarda doğrudur [@hrushovskizilber1996; @castle2024]. Sanının geçerli olduğu durumların genel bir betimlemesini bilmiyoruz.

## Buradan nereye

Bölüm 12, tiplerin tanımlanabilir olduğu, ama bir rankın var olması gerekmeyen kararlı teorileri inceler. Planlanan F19 cildi teorilerin modellerine göre sınıflandırılmasını ele alır.

## Başka kitaplar

- Ayırt edilemezler ve ω-kararlı teoriler üzerine bölümler [@marker2002, Bölüm 5 ve 6].
- Sayılamaz kardinallerde kategorik teoriler ve Morley rankı üzerine bölümler [@tentziegler2012, Bölüm 5 ve 6].
- Kruckman'ın ücretsiz ders notları; teoreme aynı yolla gider ve birçok örnek içerir [@kruckman2022].
- Chernikov'un ücretsiz ders notları; teorem Kısım 2.9'dadır ve ardından geometrik kararlılık teorisi gelir [@chernikov2017].
- Morley teoreminden sonra konu üzerine bütün bir kitap [@baldwin1988].
