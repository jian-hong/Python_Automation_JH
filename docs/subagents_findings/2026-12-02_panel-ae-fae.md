# AE/FAE Logic DC panel (Customise / pin / truth / results)

Date: 2026-12-02
Keywords: path-b, panel, customise, vcc_plan, card-signed, instrument_map, CHA then CHB, settle steps, all-high, all-low, expected vs measured, results-paths, G07 VOH N_A
**main_idea:** Make Setup Logic DC recipe readable for non-coder AE/FAE on all 24 CONFIRMED parts: vcc_plan chips/ranges keep card-signed VIH_min formulas on Save Version overlay, per-test pass_mode + limit source badges, PSU_MSO hides Freq/Amp, instrument channel map + settle steps + 2Gxx CHA then CHB, truth/isolation 2^n + VOH/VOL/IOZ vectors, Results expected vs measured and Version Excel/CSV/report.json/STS PDF paths. Fail-closed: no invented limits, G07 VOH N_A, IOZ only with OE, RS164 not 2^n, HOLD/PARKED stay out of SIM 24.

## Cite
- ate/ui/web/index.html app.js styles.css UI_CONTRACT.md
- ate/tests/logic/product_model.py instrument_channel_rows panel_vector_guide
- python -m ate.core.check_ui_contract check_logic_dc check_logic_dc_sim check_family_load
