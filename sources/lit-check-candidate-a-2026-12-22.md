# Literature check of 2026-12-22 for candidate A: the report as received

This file keeps, unchanged below the line, the report on candidate A that the language model Muse (Meta) wrote at the operator's request on 2026-12-22.
Claude Code (Anthropic) received it through the operator and wrote only this preface.
The text received ends in the middle of the section on Judd, Yeltekin and Conklin; nothing after that point reached Claude Code.
The report gives DOIs only for Abreu–Sannikov and Abreu–Brooks–Sannikov. The DOIs of the other two works are in `ledger/lit-check-2026-12-22.toml`.

---

［候補A文献照合報告書の本文（台帳記録用、2026-12-22）］

報告書ファイル: trinity-candidateA-literature-2026-12-22.md
以下、文献ごとに「どの節を読んだか」を台帳へ写せる形で渡します。

■ Abreu–Sannikov（2014）―― 全文
書誌: Dilip Abreu and Yuliy Sannikov, "An algorithm for two-player repeated games with perfect monitoring", Theoretical Economics 9 (2014), 313–338. DOI: 10.3982/TE1302.
根拠: 誌の公開 PDF の全文。
読んだ節: 要旨、Theorem 1（§3）、付録 Theorem 4、§3 末尾（p.317）の三人以上への言及。
内容: 二人専用で極点集合 E は有限、|E| ≤ 3|A|。三人以上については §3 末尾で「この事実だけからは極点の個数への上界は出ない」と述べるのみで、命題 (i) の弱い形だけを支持し、無限性の存在証明 (ii) は含まない。Claude Code の読みは正確だが、それは (i) であって (ii) ではない。

■ Abreu–Brooks–Sannikov（2020）―― 全文＋公式補遺【決定的】
書誌: Dilip Abreu, Benjamin Brooks, and Yuliy Sannikov, "Algorithms for Stochastic Games with Perfect Monitoring", Econometrica 88(4) (July 2020), 1661–1695. DOI: 10.3982/ECTA14357.
根拠: 著者公開の本文 PDF（2019-12-31 日付の著者稿）全文、および公式補遺（Online Appendix）全文（Econometric Society の補遺 PDF と著者サイト版の両方を確認）。
読んだ節: 要旨、§5.1「The complexity of V」、補遺 Appendix A（A.1–A.7）。
内容: 要旨に「プレイヤーが二人より多い場合、極端均衡利得の数が可算無限になりうることを例によって示す」と明記。§5.1 で三人プレイヤー・各3行動の繰り返しゲーム（状態は一つ）の具体例を δ=1/2（有理数）で構成し、可算無限個の極端均衡利得を持つことを示す。均衡でプレイされうるのは4プロファイルのみ。構造は、最小利得フェイス上に極点の列が二つの集積点へ収束し、各反復で極点が12個ずつ増えて落ちないため無限に増え続ける（補遺 A.7）。集積点は ((9+√5)/2, (11+√5)/2, 3) の置換で、重み α*=3−√5 は自己整合の二次方程式の根、つまり集積点は Q(√5) の元。著者らは利得を摂動しても同じ構造が残るとも述べている。
三命題への対応: (ii) を完全に支持（具体的な三人ゲーム、δ=1/2 で可算無限個の極点）。E はコンパクト凸なので (iii) も直ちに従う。(i) の上界の非存在もこの例で確定。
Trinity 側との対応: δ=118/125 の観察（Q*∈Q(√2606) へ有理候補点が幾何級数的に集積するらしい様子）は機構まで同型。ただし Trinity 側の無限性は未証明のままで、ABS は G3 については何も証明しない。

■ Mailath–Obara–Sekiguchi（2002）―― 全文（ワーキングペーパー版）
書誌: George J. Mailath, Ichiro Obara, and Tadashi Sekiguchi, "The maximum efficient equilibrium payoff in the repeated prisoners' dilemma", Games and Economic Behavior 40(1) (July 2002), 99–122.
根拠: 全文。出版版は有料だが、同一論文の PIER Working Paper 01-014（University of Pennsylvania、2001年11月）が無料公開されており、その全文を読んだ（PDF はフォント符号化でテキスト抽出が文字化けするが復号して読解）。要旨は出版社ページと著者所属ページでも別途確認。
読んだ範囲: WP 全文。
内容: 対象は二人の繰り返し囚人のジレンマで、問いはプレイヤー1の最大の効率的均衡利得だけ。前提として公共ランダム化装置は無い。結果は、臨界値より上では全ての効率的・実行可能・個人合理的な利得が維持でき、臨界値より下では開かつ稠密な δ の集合で最大効率利得は均衡利得にならず、その場合の最良の効率的均衡成果は eventually cyclic になる。逆に最大効率利得が均衡利得になる δ は非可算個ある。ここでの「非可算個」は δ の集合についての主張で、固定した δ での極点の個数ではない。
三命題への対応: (i)(ii)(iii) のいずれも支持しない。MOS 保留はこの論文については解消。出版版との細部の差異は未照合（残件）。

■ Judd–Yeltekin–Conklin（2003）―― 全文
書誌: Kenneth L. Judd, Sevin Yeltekin, and James Conklin, "Computing Supergame Equilibria", Econometrica 71(4) (July 2003), 1239–1254（Notes and Comments）。
根拠: 全文（著者公開の2000年9月改訂稿。出版版との細部の差異は未照合）。
内容: 一般の N 人・無限回繰り返しゲーム（完全モニタリング、公共ランダム化あり）の均衡利得集合を計算する三段階法。外側近似、内側近似、ray 法。多面体は近似の道具であり、真の集合が多面体であるとは主張していない。公共ランダム化が無い場合の集合の悪さは Sorin (1986) の非凸例を引いて注意しているが、命題の種類が違う。
三命題への対応: いずれも支持しない。候補Aとの関係は方法論の
