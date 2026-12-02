#!/usr/bin/env python3
"""【S1-BRAND-011】品牌语气关键词自检脚本：逐条核对验收标准并打印判定。"""
import sys
from pathlib import Path

try:
    import yaml
except ImportError:
    print("PyYAML 未安装：pip install pyyaml")
    sys.exit(2)

data = yaml.safe_load(Path(__file__).resolve().parents[1].joinpath("data/voice-keywords.yaml").read_text(encoding="utf-8"))

checks = []
keywords = data["keywords"]
checks.append(("共 4 个关键词", len(keywords) == 4, f"实际 {len(keywords)} 个"))

required_fields = ["keyword", "is_definition", "is_not_definition", "positive_example", "negative_example"]
complete = all(all(k.get(f) for f in required_fields) for k in keywords)
checks.append(("每个关键词都有「是/不是」定义与正反例句", complete,
               "四项齐全" if complete else "存在缺失"))

scenarios = data["scenario_tone"]
checks.append(("场景语气表覆盖 5 种场景", len(scenarios) == 5, f"实际 {len(scenarios)} 种"))
tone_ok = all(s.get("scenario") and s.get("tone") and s.get("example") for s in scenarios)
checks.append(("每个场景都有语气与例句", tone_ok, "全部齐全" if tone_ok else "存在缺失"))

# 虚构性检查：例句不得出现真实企业/机构名（与已知真实品牌词表比对）
real_brands = ["阿里巴巴", "腾讯", "字节跳动", "华为", "小米", "京东", "美团", "万科", "恒大"]
all_examples = " ".join(
    [k["positive_example"] + k["negative_example"] for k in keywords]
    + [s["example"] for s in scenarios]
)
hit = [b for b in real_brands if b in all_examples]
checks.append(("例句全部虚构，不含真实企业名", not hit, "无命中" if not hit else f"命中：{hit}"))

all_pass = True
for label, ok, detail in checks:
    print(f"[{'PASS' if ok else 'FAIL'}] {label} —— {detail}")
    all_pass = all_pass and ok
print("OVERALL:", "PASS" if all_pass else "FAIL")
sys.exit(0 if all_pass else 1)
