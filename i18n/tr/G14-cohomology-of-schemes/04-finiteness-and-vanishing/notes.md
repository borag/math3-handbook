---
title: "Notlar"
source: content/G14-cohomology-of-schemes/04-finiteness-and-vanishing/notes.md
source_hash: "afa11a46"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Serre, @thm:sfin-serre teoreminin iki maddesini de 1955'te, cebirsel kapalı bir cisim üzerindeki projektif varyeteler için ispatladı [@serre1955]. Bunlar, makalesinin No. 66 kısmındaki Teorem 1 ve 2'dir. Orada, sonluluğun bütün tam varyeteler için geçerli olduğunu tahmin etmenin doğal olduğunu ekler. No. 79 ve No. 80'de bir koherent demetin Euler karakteristiğini tanıtır ve $\chi(V, \mathcal{O}_V)$'ye $V$'nin aritmetik cinsi der. Klasik $p_a$ sayısının farklı olduğunu, boyutu $p$ olan bir $V$ varyetesi için $\chi(V, \mathcal{O}_V) = 1 + (-1)^pp_a(V)$ olduğunu belirtir. @def:sfin-arithmetic-genus klasik olanıdır.

Grothendieck, has morfizmalar için sonluluğu 1961'de ispatladı. [@grothendieck1961] içinde dévissage Teorem 3.1.2, @thm:sfin-proper ise Teorem 3.2.1'dir. Oradaki Sonuç 3.1.3, direkt toplam terimleri altında kapalı olan sınıflar için bir biçimdir. Bol demetler için ölçüt Önerme 2.6.1'dir.

Mumford düzenliliği, bir yüzey üzerindeki eğriler hakkındaki kitabının 14. ve 15. derslerinde tanıttı [@mumford1966]. Onunla, bir projektif uzayın verilen derecedeki alt varyetelerinin sınırlı bir aile oluşturduğunun basit ve doğrudan bir ispatını verdi. Kleiman bunu, Picard şeması üzerine yazısında anlatır [@kleiman2005]. Nitsure, @thm:sfin-mumford teoreminin arkasındaki lemmanın, Mumford'a göre Castelnuovo'ya ait olduğunu yazar [@nitsure2005].

@exr:sfin-low-degree alıştırmasının $d - 1$ sınırı, cebirsel kapalı bir cisim üzerinde, $\mathbb{P}^3$'te derecesi $d$ olan, tamlık şeması olan ve bir düzlemin içinde olmayan bütün eğriler için geçerlidir. Bunu Gruson, Lazarsfeld ve Peskine ispatladı [@grusonlazarsfeldpeskine1983]. Giaimo onların sonucunu bağlantılı indirgenmiş eğrilere genişletti [@giaimo2006].

## Buradan nereye

Bölüm 5, dualitenin ispatına başlamak için @thm:sfin-serre teoremini kullanır ve Bölüm 6, bir eğri üzerindeki bir doğru demetinin Euler karakteristiğinden başlar. Bölüm 8, $\chi$'nin düz ailelerde sabit olduğunu gösterir. Bölüm 9, $\chi(\mathcal{F}(m))$'nin $m$'nin bir polinomu olduğunu ispatlar ve bir ideal demetinin düzenliliğini bu polinomla sınırlar. Kompakt karmaşık manifoldlar üzerinde Cartan ve Serre'in aynı biçimde analitik teoremleri vardır. Bunlar N15'e aittir.

Mathlib [@mathlib2026], `AlgebraicGeometry.finite_appTop_of_universallyClosed` içinde, bir cisim üzerinde has bir tamlık şemasındaki global fonksiyonların, o cismin sonlu bir genişlemesini oluşturduğunu ispatlar. Bu, @cor:sfin-functions sonucunun bir parçasıdır ve oradaki ispat kohomoloji kullanmaz. Orada bir kompleksin Euler karakteristiği de vardır: `HomologicalComplex.eulerChar`. Kasım 2026 sürümünde şemalar üzerindeki koherent demetleri, bol demetleri ya da bu bölümün teoremlerini bulamadık.

## Başka kitaplar

Stacks projesi düzenliliği Kısım 33.35'te her cisim üzerinde ele alır [@stacksproject2026]. Koszul kompleksi yerine, sonsuz bir cisme geçer ve hiperdüzlemler kullanır. Serre'in teoremlerine başka yaklaşımlar için Hartshorne'u [@hartshorne1977] ve Vakil'i [@vakil2025] okuyun. Dereceli modüllerin düzenliliği için Eisenbud'u [@eisenbud1995] okuyun.
