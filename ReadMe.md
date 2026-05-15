Script/
├── Core/                         # 核心系统
│   ├── GameManager              // 全局状态机
│   ├── StateMachine            // 状态机系统
│   ├── EventSystem             // 事件系统
│   └── SaveSystem              // 存档系统
│
├── Battle/                      # 战斗系统
│   ├── BattleManager           // 单场战斗控制器
│   ├── TurnSystem              // 回合系统
│   └── ActionQueue             // 行动队列
│
├── Entity/                      # 角色实体
│   ├── Base                    // 抽象父类
│   ├── Player                  // 玩家
│   └── Enemy                   // 敌人
│
├── Card/                        # 卡牌系统
│   ├── CardData                // ScriptableObject 数据
│   └── CardObject              // 卡牌实例
│
├── Relic/                       # 遗物系统
│   ├── RelicData
│   └── RelicObject
│
├── Buff/                        # Buff系统
│   ├── BuffData
│   └── BuffObject
│
├── Map/                         # 地图系统
│
└── UI/                          # UI系统

Animator/                        # 动画控制器

Resources/
├── Animation                   # 动画资源
├── Sound                       # 音效资源
└── Pictures                    # 图片资源

Scenes/                         # 场景文件