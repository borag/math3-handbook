---
title: Notlar
source: content/D11-olympiad-combinatorics/12-games/notes.md
source_hash: "69a16681"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Tarihçe

E. Zermelo 1913'te, bir satranç oyuncusunun kazanan bir konumda olmasının ne anlama geldiğini ve böyle bir galibiyetin kaç hamle sürebileceğini sordu [@zermelo1913]. Sonraki yazarlar onun sonucunu şu iddia olarak ifade etti: bir oyuncu galibiyeti zorlayabilir ya da iki oyuncu da en azından beraberliği zorlayabilir. @thm:cgt-zermelo bu fikre dayanır. U. Schwalbe ve P. Walker bu ifadeleri onun makalesiyle karşılaştırır ve onun geriye doğru tümevarım kullanmadığını belirtir [@schwalbe2001]. C. L. Bouton, Nim oyununu 1901'de çözdü ve ona bu adı verdi [@bouton1901]. Altı yıl sonra W. A. Wythoff, adını taşıyan iki yığınlı oyunu çözdü ve cevabında altın oranı kullandı [@wythoff1907]. R. P. Sprague 1935'te [@sprague1935], P. M. Grundy ise 1939'da [@grundy1939], @thm:cgt-sprague-grundy sonucunu birbirinden bağımsız olarak buldu. R. K. Guy ve C. A. B. Smith 1956'da Kayles oyununun ve aynı türden pek çok başka oyunun değerlerini hesapladı ve Kayles'in 12 periyodunu ispatladı [@guy1956].

P. Hein, Hex oyununu 1942'de icat etti ve Aralık 1942'den başlayarak Danimarka gazetesi Politiken'de Polygon adıyla bu oyun hakkında yazdı [@hayward2019]. J. Nash oyunu 1948'de Princeton'da yeniden buldu. M. Gardner, Hex'te ilk oyuncunun kazanma stratejisi olduğunun ispatını Nash'e atfeder. Bu, @prop:cgt-hex-first içindeki strateji çalma ispatıdır [@lagarias1999]. D. Gale, Chomp oyununu 1974'te anlattı [@gale1974]. 1979'da Hex teoremini ispatladı ve bu teoremin düzlemde Brouwer'in sabit nokta teoremine denk olduğunu gösterdi [@gale1979].

Üç adlandırılmış problem Putnam yarışmasından gelir. @prop:cgt-prime-heap içindeki yığın 2006 yılının A2 problemidir [@putnam2006], @prop:cgt-polyhedron içindeki çokyüzlü 2002 yılının B2 problemidir [@putnam2002], @prop:cgt-pegs içindeki çiviler ise 2020 yılının B2 problemidir [@putnam2020].

## Buradan nereye

Bu bölümdeki bütün oyunlar tarafsızdır: iki oyuncunun da hamleleri aynıdır. Satranç ya da Go gibi taraflı bir oyunda oyuncuların hamleleri farklıdır. J. H. Conway 1970'lerde taraflı oyunlar için bir teori kurdu. Bu teoride her oyunun bir değeri vardır. Bu değer bir sayı olabilir, bu bölümdeki değerler gibi bir nimber olabilir ya da bunların hiçbiri olmayabilir. Bu teori [@berlekamp2001] kaynağının konusudur.

C21, Oyun Teorisi, başka türden oyunları inceler: oyuncuların aynı anda ve gizli bilgiyle seçim yaptığı oyunlar. Onun varlık teoremleri Brouwer'in sabit nokta teoremini kullanır. Bu, Gale'in Hex ile ilişkilendirdiği teoremdir.

Bu, D11'in son bölümüdür. Önceki bölümlerin yöntemleri burada geri döner. P-konumları, Bölüm 2'deki gibi bir değişmez küme oluşturur. Oyunların bittiğini gösteren ispatlar, Bölüm 3'teki gibi monovaryantlardır. Kazanma stratejisi ise Bölüm 11'deki gibi bir yapıdır.

## Başka kitaplar

[@berlekamp2001], kombinatoryal oyunlar üzerine klasik kitaptır. İlk cildinde Nim, Kayles, Wythoff oyunu ve çok daha fazlası vardır. [@engel1998] kitabında oyunlar üzerine bir bölüm vardır. Bu bölümde @exr:cgt-take-three ve @exr:cgt-dominoes içindekine benzer, çok sayıda kısa problem bulunur.
