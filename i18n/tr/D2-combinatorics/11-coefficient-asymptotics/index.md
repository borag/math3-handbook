---
title: "Katsayıların asimptotiği: kutuplar, eyer noktaları ve tekillik analizine ilk bakış"
source: content/D2-combinatorics/11-coefficient-asymptotics/index.md
source_hash: "e002e52a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$[n]$ kümesinin sıralı bölüntülerinin üstel üreteç fonksiyonu, Bölüm 8'e göre $1/(2 - e^x)$'tir ve sayıları $1, 1, 3, 13, 75, 541, 4683$ olur. $n!/\bigl(2 (\log 2)^{n+1}\bigr)$ formülü $n = 5$ için $540.9985$, $n = 10$ için $102\,247\,563.005$ verir. Gerçek değer $102\,247\,563$'tür. Formül tek bir noktadan gelir: $2 - e^x$ paydasının sıfır olduğu $x = \log 2$ noktasından. @fig:acf-opening içindeki resim, $1/(2 - e^z)$ fonksiyonunun büyüklüğünü karmaşık düzlem üzerinde gösterir. Paydanın her sıfırında bir sivri tepe vardır.

::: figure fig:acf-opening {fig=d2-acf-opening width=1.0}
$\lvert 1/(2 - e^z) \rvert$ büyüklüğü, karmaşık düzlemin bir parçası üzerinde, 3 yüksekliğinde kesilmiş bir kabartma olarak. Sivri tepeler $\log 2 + 2 \pi i k$ kutuplarıdır. Gerçek eksendeki $\log 2$ noktasındaki tepe renklidir: 0'a en yakın olandır ve katsayıların büyümesini verir. Sonrakiler 0'dan yaklaşık $6.32$ uzaktadır ve küçük hatayı verirler.
:::

Bu bölüm, bir üreteç fonksiyonun katsayılarının büyümesini fonksiyonun kendisinden bulur. İki ilke yol gösterir. 0'a en yakın tekilliklerin yeri üstel büyümeyi verir, yukarıdaki $(1/\log 2)^n$ gibi. Bu tekilliklerin yapısı ise daha yavaş büyüyen çarpanı verir, Catalan sayılarındaki $C_n \sim 4^n / (\sqrt{\pi} \, n^{3/2})$ ifadesinin $n^{-3/2}$ çarpanı gibi. Fonksiyonun hiç tekilliği olmadığında, $e^x$ ya da $e^{e^x - 1}$ örneklerindeki gibi, tekilliğin yerini bir eyer noktası alır.

Bu bölüm, analitik kombinatoriğe ilk bakıştır. Temel kısımları yalnızca pozitif terimli serileri kullanır ve $p(n) \le e^{\pi \sqrt{2n/3}}$ gibi keskin üst sınırları ispatlar. Üç Bağlantı kısmı, tam teoremleri vermek için N1'in analizini kullanır: yakınsaklık yarıçapı, eyer noktası yöntemi ve karekökler için transfer teoremi.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir dizinin üstel büyüme hızını üreteç fonksiyonundan bulmak ve $a_{n+1}/a_n$ oranlarını bununla karşılaştırmak;
- rasyonel bir fonksiyonun ve 0'a en yakın basit kutbu olan bir fonksiyonun katsayılarının asimptotik biçimini bulmak;
- bir katsayıyı $A(r)/r^n$ ile sınırlamak ve en iyi $r$'yi, yani eyer noktasını seçmek;
- bir katsayıyı eyer noktası yöntemiyle tahmin etmek, Stirling formülünü ve Bell sayılarının ve involüsyonların büyümesini elde etmek;
- Catalan, Motzkin ve Schröder sayılarının büyümesini bir karekök tekilliğinden okumak;
- $\log p(n) \le \pi \sqrt{2n/3}$ eşitsizliğini ispatlamak ve kesin $p(n)$ değerini Hardy ve Ramanujan formülüyle karşılaştırmak.

## Ön koşullar

D1'den [[formal-power-series|formal kuvvet serilerini]], [[catalan-number|Catalan sayılarını]] (Bölüm 7), [[bell-number|Bell sayılarını]] (Bölüm 8) ve Bölüm 16'daki [[big-o-notation|büyük O gösterimini]] bilmeniz gerekir. Bu kitaptan Bölüm 5'teki bölüntü sayılarına ve Bölüm 6'daki rasyonel fonksiyonların büyüme hızlarına ihtiyacınız vardır. Ayrıca Bölüm 7'deki [[motzkin-number|Motzkin]] ve [[schroeder-number|Schröder sayılarına]] ve [[unlabelled-rooted-tree|köklü ağaçlara]], Bölüm 8'deki üstel üreteç fonksiyonlara da ihtiyacınız vardır. Temel kısımlar, okul rafındaki gerçek üstel ve logaritma fonksiyonlarını ve karmaşık sayıları kullanır. Bağlantı kısımları N1'den limitleri, kuvvet serilerini ve integralleri kullanır.
