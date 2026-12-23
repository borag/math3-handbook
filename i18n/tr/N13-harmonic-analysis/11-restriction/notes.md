---
title: "Notlar"
source: content/N13-harmonic-analysis/11-restriction/notes.md
source_hash: "785c5a57"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Stein 1960'larda, $L^p$'deki bir fonksiyonun Fourier dönüşümünün bazı $p > 1$'ler için bir küreye kısıtlanabildiğini buldu. Fefferman'ın 1970 tarihli makalesi bu sonucu ve onun Bochner-Riesz ortalamaları için kullanımını içerir [@fefferman1970]. Tomas 1975'te, küre üzerinde $2$ üssüyle, uç noktanın altındaki bütün $p$'ler için sınırı ispatladı [@tomas1975], Stein ise uç noktayı ispatladı. 1974'te Zygmund hem $\mathbb{R}^2$'deki çemberi hem de bir çember üzerindeki tam sayı noktalarını ele aldı [@zygmund1974]. Strichartz 1977'de kuadratik yüzeyleri inceledi ve diferansiyel denklemlerin çözümleri için uzay-zaman sınırları çıkardı [@strichartz1977]. Keel ve Tao, uzayda ve zamanda farklı üslerle uç nokta durumlarını ispatladı [@keeltao1998].

Düzlemde Carleson ve Sjölin, Bochner-Riesz ortalamaları için sınırları 1972'de ispatladı [@carlesonsjolin1972]. Daha yüksek boyutlarda Bourgain 1991'de Stein ve Tomas'ın üssünün ötesine geçti [@bourgain1991]. İspatı, birçok yöndeki ince tüpler için sınırlar kullanır. Ayrıştırma (decoupling) [@bourgaindemeter2015] ve polinomla bölme [@guth2016] daha sonraki araçlardır. Foschi, $n = 1$ ve $n = 2$ için @thm:hrs-strichartz teoremindeki en iyi sabitleri buldu [@foschi2007].

## Buradan nereye

Bölüm 12 kısıtlamayı, her yönde bir doğru parçası içeren kümelerle ilişkilendirir ve yuvarın $p \ne 2$ için $L^p$ üzerinde bir çarpan olmadığını ispatlar. N22, Kısım 11.5'in sınırlarını, daha çok üsle, doğrusal olmayan dağılmalı denklemler için kullanır. N36 ayrıştırmayı ele alır.

## Başka kitaplar

[@stein1993, Bölüm VIII ve IX] Stein-Tomas teoremini analitik bir operatör ailesiyle ispatlar ve Bochner-Riesz ortalamalarını ele alır. [@mattila2015, Bölüm 19-21] küre ve düzlem için teoremi içerir. [@demeter2020, Bölüm 1 ve 2] kısıtlamayla başlar ve ayrıştırmaya götürür.

Mathlib'de $L^1$, $L^2$ ve $\mathcal{S}$ üzerinde Fourier dönüşümü ve kürenin yüzey ölçüsü vardır [@mathlib2026]. Kısıtlama teoremi yoktur.
