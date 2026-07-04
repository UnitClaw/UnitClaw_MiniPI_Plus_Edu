# UnitClaw_MiniPI_Plus_Edu

Mini PI Plus 20DOF 人形机器人全栈教学代码

## 硬件适配

| 硬件平台 | 适配状态 |
|---------|---------|
| 对应 UnitClaw 硬件 | ✅ 完整支持 |

## 环境部署

```bash
# Ubuntu 一键部署
chmod +x install_env.sh
./install_env.sh

# 手动安装 Python 依赖
pip install -r requirements.txt
```

## 目录结构

```text
UnitClaw_MiniPI_Plus_Edu/
├── 01_全身动作库实训模块/
├── 02_Isaac_Lab人形Sim2Real强化学习/
├── 03_离线语音输入输出/
├── 04_LLM语音自然语言整机控制/
├── 05_人形数字孪生双向联通/
├── 06_人体姿态识别映射人形复刻/
├── 07_柔顺拖动示教与轨迹复现/
├── 08_人形VLA视觉-语言-端到端动作/
├── 09_Optional_Dex_Hand人形灵巧手高阶选修/
├── scripts/
├── .gitignore
├── install_env.sh
├── requirements.txt
├── 素材归档索引.md
└── README.md
```

## 素材归档

教学视频、数据集、3D 模型等大文件**不纳入 Git 仓库**，统一存放在外部归档目录：
`C:\2. WWNT\0.1 素材归档\MiniPI人形机器人配套素材`

详见 `素材归档索引.md`。

## 开源协议

本仓库代码遵循 **GNU General Public License v3.0 (GPLv3)**

1. 校内实验室自用、课堂教学、毕业设计研究无强制开源约束；
2. 若修改本代码后对外销售硬件设备、交付商用实训平台，全部衍生源码必须完整公开；
3. 禁止闭源封装本代码作为同类教学产品对外售卖；
4. 如需商用闭源授权，请联系广东省万物拟态机器人股份有限公司商务渠道申请商业授权。

---

© 广东省万物拟态机器人股份有限公司 | 官网：[UnitClaw.cn](https://UnitClaw.cn)
