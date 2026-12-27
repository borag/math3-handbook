---
title: Notlar
source: content/N20-geometric-measure-theory/12-simons-cone-bernstein/notes.md
source_hash: "cef95914"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Bernstein iki değişkenli fonksiyonlar için teoremini 1915'te, eğriliği pozitif olmayan yüzeyler üzerine bir sonucun uygulaması olarak ispatladı [@bernstein1915]. Fleming 1962'de en küçükleyen konilerle yeni bir ispat verdi [@fleming1962]. De Giorgi 1965'te $m = 3$ durumuna [@degiorgi1965], Almgren 1966'da $m = 4$ durumuna ulaştı [@almgren1966]. Simons 1968'de özdeşliğini buldu ve teoremi $m \le 7$ için ispatladı, ayrıca $S^3 \times S^3$ üzerindeki koninin kararlı olduğunu gösterdi [@simons1968]. Bir yıl sonra Bombieri, De Giorgi ve Giusti bu koninin en küçük alana sahip olduğunu gösterdi ve $\mathbb{R}^8$ üzerinde hiperdüzlem olmayan grafiği kurdu [@bombieri1969]. Moser'in sınırlı gradyanlar için teoremi 1961 tarihlidir [@moser1961].

Federer tekil küme için $n - 8$ sınırını 1970'te ispatladı [@federer1970]. Lawson simetrisi olan yüzeyleri ağırlıklı eğriler olarak inceledi ve başka konilerin de en küçük alana sahip olduğunu ispatladı [@lawson1972]. Schoen, Simon ve Yau 1975'te kararlı hiperyüzeylerin eğriliği için sınırlar buldu [@schoensimonyau1975]. @thm:scon-simons için verilen kısa ispat 2009 tarihlidir [@dephilippispaolini2009].

## Buradan nereye

N34, ikinci varyasyonu Ricci eğriliğinin işin içine girdiği eğri bir uzayda ele alır ve indeksi verilen minimal yüzeyler bulur. G44, pozitif skaler eğrilikli manifoldları incelemek için kararlı hiperyüzeyleri kullanır. G3 Bölüm 11'de $\mathbb{R}^3$ içindeki minimal yüzeylerin örnekleri vardır.

## Başka kitaplar

[@giusti1984] ikinci kesiminde minimal konileri ve Bernstein problemini, [@maggi2012] ise en küçük çevreli kümeleri ele alır. [@simon1983a] akımlar ve varifoldlarla çalışır. [@coldingminicozzi2011], kararlılığın ana temalardan biri olduğu bir minimal yüzeyler dersidir. Mathlib'de altmanifoldların alanı ve sonlu çevreli kümeler yoktur [@mathlib2026], bu yüzden burada yalnızca @exr:scon-lean için biçimsel bir ispat vardır.
