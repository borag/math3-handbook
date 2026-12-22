---
title: Notlar
source: content/A3-groups/04-group-actions/notes.md
source_hash: "0a32e1af"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

Soyut bir grubu ilk kez tanımlayan 1854 tarihli makalesinde [@cayley1854] Cayley, bir grubun tablosundaki satırların, grubun elemanlarının permütasyonları olduğunu ve farklı elemanların farklı permütasyonlar verdiğini gözlemledi. Bu eşleştirmenin çarpımları koruduğunu açıkça söylemedi ve Burnside'ın kitabı teoremi Jordan'a atfeder [@burnside1897]. Cayley teoremi adı artık yerleşmiştir.

Cauchy 1845'te, mertebesi bir $p$ asalına bölünen bir permütasyon grubunun mertebesi $p$ olan bir eleman içerdiğini ispatladı. @sec:act-cauchy kısmındaki, demetler ve bir döndürme kullanan kısa ispat, McKay'in 1959 tarihli tek sayfalık bir notunda yer aldı [@mckay1959].

Yörünge sayısının sabit noktaların ortalama sayısı olduğu, Cauchy tarafından 1845'te biliniyordu. Frobenius bunu 1887'de kullandı [@frobenius1887] ve Burnside, Frobenius'a atıf yaparak 1897 tarihli kitabında ispatladı [@burnside1897]. Bu yüzden Burnside lemması adı yanlış bir addır. Bazı yazarlar ona Cauchy-Frobenius lemması ya da Burnside'ın olmayan lemma der. Pólya, 1937'de bu sayımı renklendirmeleri ve kimyasal bileşikleri saymak için genel bir yönteme dönüştürdü [@polya1937]. @exr:act-polya alıştırması onun makalesinin başlangıcını izler. Gustafson'ın 1973 tarihli notu [@gustafson1973], @exr:act-commuting-probability alıştırmasındaki $5/8$ sınırını ispatladı.

## Buradan nereye

Bölüm 5, bu bölümün uygulamasıdır. Sylow teoremleri, grupların kendi alt kümeleri üzerindeki ve eşlemeyle alt grupları üzerindeki etkilerinden gelir. İspatlarındaki her sayım, @prop:act-fixed-points-mod-p önermesindeki gibi, $p$ modülünde bir sabit nokta sayımıdır. Bölüm 6, $S_n$ ve $A_n$ gruplarının eşlenik sınıflarını bulur, $n \geq 5$ için $A_n$'nin basit olduğunu ispatlar ve Schreier vektörüyle birlikte yörünge algoritmasını Schreier-Sims algoritmasının ilk adımı olarak kullanır. Bölüm 7, yarı direkt çarpımlar kurmak için otomorfizmalarla etkileri kullanır. Bölüm 12, küçük mertebeli grupları sıralamak için sınıf denklemini ve yan kümeler üzerindeki etkiyi kullanır. Klasik geometri cildi düzlemin ve uzayın simetri gruplarının etkilerini inceler, kombinatorik cildi ise Pólya yöntemini daha ileri götürür.

## Başka kitaplar

[@dummitfoote2004, Bölüm 4] etkileri, Cayley teoremini, sınıf denklemini ve Sylow teoremlerini tek bir bölümde ele alır. [@rotman1995, Bölüm 3] etkileri $G$-kümeleri olarak ele alır ve yörüngeleri Burnside lemmasıyla sayar.
