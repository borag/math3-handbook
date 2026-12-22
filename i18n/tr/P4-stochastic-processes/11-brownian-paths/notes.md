---
title: "Notlar"
source: content/P4-stochastic-processes/11-brownian-paths/notes.md
source_hash: "3b1527c3"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Alexander Khinchin yinelenmiş logaritma yasasını 1924'te yazı tura atışları için buldu [@khinchin1924]. Mörters ve Peres, kesin süreklilik modülünü Paul Lévy'nin 1937 tarihli kitabına atfeder [@levy1937; @morters2010]; onun 1948 tarihli kitabı ise Brown hareketi üzerinedir [@levy1948]. Raymond Paley, Norbert Wiener ve Antoni Zygmund 1933'te hemen hemen hiçbir yolun türevi olmadığını ispatladı [@paley1933b]. Aryeh Dvoretzky, Paul Erdős ve Shizuo Kakutani artış noktaları üzerine teoremi 1961'de yayımladı [@dvoretzky1961]. Kısım 11.2'nin 0-1 yasası Robert Blumenthal'ın adını taşır [@blumenthal1957].

## Buradan nereye

Bölüm 12, Markov özelliğini durma zamanlarına genişletir. Maksimumun dağılımını bulur ve hemen hemen kesin olarak hiçbir sıfırın yalıtılmış olmadığını gösterir. Bölüm 13, yinelenmiş logaritma yasasını bağımsız ve aynı dağılımlı değişkenlerin toplamlarına taşır. P6, $B$'ye göre integrali kurar.

## Başka kitaplar

Peter Mörters ve Yuval Peres (2010) bu bölümün konularının çoğunu ve istisnai an kümelerinin büyüklüklerini ele alır [@morters2010]. Rick Durrett'in (2019) kitabında Brown hareketi üzerine bir bölüm vardır [@durrett2019].

## Lean

Mathlib ölçeklenmiş, yansıtılmış ve kaydırılmış sürecin Brown hareketleri olduğunu ispatlar: `ProbabilityTheory.IsBrownianReal.smul`, `ProbabilityTheory.IsBrownianReal.neg` ve `ProbabilityTheory.IsBrownianReal.shift`. Kaydırılmış sürecin sabit tutulan bir ana kadarki geçmişten bağımsızlığı `ProbabilityTheory.IsPreBrownianReal.indepFun_shift`'tir [@mathlib2026]. Bu, $\mathcal{F}_{s+}$ için değil, $s$'ye kadarki geçmiş için ifade edilmiştir.
