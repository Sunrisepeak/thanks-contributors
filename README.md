# Thanks, Contributors!

> `thanks-contributors`是一个自动统计组织或多个项目贡献者的开源工具

[![Github Action](https://img.shields.io/badge/Github-Action-7FFFD4?logo=github-actions&logoColor=white)](https://github.com/marketplace/actions/thanks-contributors)
[![Github Template](https://img.shields.io/badge/Github-Template-181717?logo=github&logoColor=white)](https://github.com/new?template_name=thanks-contributors&template_owner=Sunrisepeak)
[![License](https://img.shields.io/badge/license-Apache_2.0-blue.svg)](LICENSE)
[![GitHub Pages](https://img.shields.io/badge/GitHub-Pages-32CD32?logo=github&logoColor=white)](https://Sunrisepeak.github.io/thanks-contributors)

| [English](README.md) - [文档](docs/README.md) - [主页](https://Sunrisepeak.github.io/thanks-contributors) |
| --- |

## ✨功能

- 可自定义单仓库或多仓库组合的贡献者统计
- `template`一键配置, 默认统计仓库所在用户的所有公开仓库
- 支持`Github Action`和本地使用
- 支持`Github Pages`自动部署&同步更新
- 支持`贡献者图片墙`和`Markdown贡献者列表`两种格式

## 应用场景 & 案例

- `个人主页` : 显示个人维护的所有仓库和组织 & 案例的贡献者 -> [Sunrisepeak](https://github.com/Sunrisepeak)
- `组织主页` : 显示组织下所有仓库的贡献者 -> [mcpp-community](https://github.com/mcpp-community)
- `单个或多个仓库` : 显示单个仓库的贡献者

## 快速开始

## 方式一: 直接使用项目模板

- 1.通过[创建thanks-contributors](https://github.com/new?template_name=thanks-contributors&template_owner=Sunrisepeak)
- 2.开启新建仓库的`Github Pages`功能 (可选)
  - `Setting -> Pages -> Build and deployment -> Source -> Github Actions`

## 方式二: 使用`GitHub Action`

> 可以通过项目的 [`Marketplace Actions`](https://github.com/marketplace/actions/thanks-contributors) 界面选择已经发布的不同版本

**action**

```yaml
- name: Thanks, Contributors!
  uses: Sunrisepeak/thanks-contributors@0.0.3
```

**完整workflows示例 - `.github/workflows/thanks-contributors.yml`**

```yaml
name: Thanks, Contributors!

on:
  workflow_dispatch:
  schedule:
    - cron: "0 3 * * *"

permissions:
  contents: write

jobs:
  collect:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Collect contributors
        uses: Sunrisepeak/thanks-contributors@0.0.3
```

**指定多个仓库或组织**

```yaml
      #...
      - name: Collect contributors
        uses: Sunrisepeak/thanks-contributors@0.0.3
        with:
            targets: 'Sunrisepeak/* d2learn/* mcpp-community/d2mcpp'
```

> [!CAUTION]
> - 注1: 默认会统计当下用户或组织所有公开仓库的贡献者, 每天自动更新一次, 如果想只统计当前仓库或自定义统计的仓库可以查看 -> [参考文档](docs/README.md)
>
> - 注2: 配置好后, 可以选择手动运行action或等定时触发后观察效果
>
> - 注3: 如果需要切换自动提交为PR的方式, 参考 [Q&A](docs/QA.md)


## 示例

> 当前用户所有公开仓库的贡献者们 - 每天自动更新

### 贡献者图片墙

> 可以在 `README.md` 或 `其他网站` 引用生成的贡献者图片墙

```bash
![](.thanks-contributors/contributors.png)
```

![](.thanks-contributors/contributors.png)

### 可点击的贡献者`Markdown`列表

> 支持自定义文件路径, 以及自定义自动更新区域

<!-- thanks-contributors-flag-start -->
<table>
<tr>
    <td align="center">
        <a href="https://github.com/Sunrisepeak">
            <img src="https://avatars.githubusercontent.com/u/38786181?v=4" width="50;" alt="Sunrisepeak"/>
            <br />
            <sub><b>Sunrisepeak</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/togg53192-cmd">
            <img src="https://avatars.githubusercontent.com/u/222877182?v=4" width="50;" alt="togg53192-cmd"/>
            <br />
            <sub><b>togg53192-cmd</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/FrozenLemonTee">
            <img src="https://avatars.githubusercontent.com/u/64787592?v=4" width="50;" alt="FrozenLemonTee"/>
            <br />
            <sub><b>FrozenLemonTee</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/ZheFeng7110">
            <img src="https://avatars.githubusercontent.com/u/194236111?v=4" width="50;" alt="ZheFeng7110"/>
            <br />
            <sub><b>ZheFeng7110</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/raghavraut">
            <img src="https://avatars.githubusercontent.com/u/282240492?v=4" width="50;" alt="raghavraut"/>
            <br />
            <sub><b>raghavraut</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/reblox01">
            <img src="https://avatars.githubusercontent.com/u/74146687?v=4" width="50;" alt="reblox01"/>
            <br />
            <sub><b>reblox01</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/rfhwef">
            <img src="https://avatars.githubusercontent.com/u/362346212?v=4" width="50;" alt="rfhwef"/>
            <br />
            <sub><b>rfhwef</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Ximiaw">
            <img src="https://avatars.githubusercontent.com/u/159742668?v=4" width="50;" alt="Ximiaw"/>
            <br />
            <sub><b>Ximiaw</b></sub>
        </a>
    </td>
</tr>
<tr>
    <td align="center">
        <a href="https://github.com/helantianshen">
            <img src="https://avatars.githubusercontent.com/u/141197888?v=4" width="50;" alt="helantianshen"/>
            <br />
            <sub><b>helantianshen</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/julixian">
            <img src="https://avatars.githubusercontent.com/u/69948116?v=4" width="50;" alt="julixian"/>
            <br />
            <sub><b>julixian</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/NopeCharon">
            <img src="https://avatars.githubusercontent.com/u/115794254?v=4" width="50;" alt="NopeCharon"/>
            <br />
            <sub><b>NopeCharon</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="#">
            <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="50;" alt="Sunrisepeak"/>
            <br />
            <sub><b>Sunrisepeak</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/lczllx">
            <img src="https://avatars.githubusercontent.com/u/202370393?v=4" width="50;" alt="lczllx"/>
            <br />
            <sub><b>lczllx</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/duyanta123">
            <img src="https://avatars.githubusercontent.com/u/248092604?v=4" width="50;" alt="duyanta123"/>
            <br />
            <sub><b>duyanta123</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/lildengzi">
            <img src="https://avatars.githubusercontent.com/u/115568350?v=4" width="50;" alt="lildengzi"/>
            <br />
            <sub><b>lildengzi</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/MoYingJi">
            <img src="https://avatars.githubusercontent.com/u/64307394?v=4" width="50;" alt="MoYingJi"/>
            <br />
            <sub><b>MoYingJi</b></sub>
        </a>
    </td>
</tr>
<tr>
    <td align="center">
        <a href="https://github.com/xllmapi-official">
            <img src="https://avatars.githubusercontent.com/u/273522812?v=4" width="50;" alt="xllmapi-official"/>
            <br />
            <sub><b>xllmapi-official</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Creativecole">
            <img src="https://avatars.githubusercontent.com/u/15854370?v=4" width="50;" alt="Creativecole"/>
            <br />
            <sub><b>Creativecole</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/DarkyHArry">
            <img src="https://avatars.githubusercontent.com/u/70789449?v=4" width="50;" alt="DarkyHArry"/>
            <br />
            <sub><b>DarkyHArry</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/lihaoze123">
            <img src="https://avatars.githubusercontent.com/u/35329574?v=4" width="50;" alt="lihaoze123"/>
            <br />
            <sub><b>lihaoze123</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/metalim">
            <img src="https://avatars.githubusercontent.com/u/230431?v=4" width="50;" alt="metalim"/>
            <br />
            <sub><b>metalim</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/RealThanhNguyxn">
            <img src="https://avatars.githubusercontent.com/u/274720769?v=4" width="50;" alt="RealThanhNguyxn"/>
            <br />
            <sub><b>RealThanhNguyxn</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/temotee2103">
            <img src="https://avatars.githubusercontent.com/u/95536550?v=4" width="50;" alt="temotee2103"/>
            <br />
            <sub><b>temotee2103</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Mq-b">
            <img src="https://avatars.githubusercontent.com/u/97590219?v=4" width="50;" alt="Mq-b"/>
            <br />
            <sub><b>Mq-b</b></sub>
        </a>
    </td>
</tr>
<tr>
    <td align="center">
        <a href="https://github.com/13eholder">
            <img src="https://avatars.githubusercontent.com/u/109021191?v=4" width="50;" alt="13eholder"/>
            <br />
            <sub><b>13eholder</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/aichibazhang">
            <img src="https://avatars.githubusercontent.com/u/14856120?v=4" width="50;" alt="aichibazhang"/>
            <br />
            <sub><b>aichibazhang</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/alib8b8">
            <img src="https://avatars.githubusercontent.com/u/115916856?v=4" width="50;" alt="alib8b8"/>
            <br />
            <sub><b>alib8b8</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/dannyward630">
            <img src="https://avatars.githubusercontent.com/u/71604164?v=4" width="50;" alt="dannyward630"/>
            <br />
            <sub><b>dannyward630</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Donggon-sys">
            <img src="https://avatars.githubusercontent.com/u/63091200?v=4" width="50;" alt="Donggon-sys"/>
            <br />
            <sub><b>Donggon-sys</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/dreamyloong2005">
            <img src="https://avatars.githubusercontent.com/u/26353528?v=4" width="50;" alt="dreamyloong2005"/>
            <br />
            <sub><b>dreamyloong2005</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/HalfAnElephant">
            <img src="https://avatars.githubusercontent.com/u/67222274?v=4" width="50;" alt="HalfAnElephant"/>
            <br />
            <sub><b>HalfAnElephant</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Hebown">
            <img src="https://avatars.githubusercontent.com/u/151939174?v=4" width="50;" alt="Hebown"/>
            <br />
            <sub><b>Hebown</b></sub>
        </a>
    </td>
</tr>
<tr>
    <td align="center">
        <a href="https://github.com/jepharaujo">
            <img src="https://avatars.githubusercontent.com/u/63349553?v=4" width="50;" alt="jepharaujo"/>
            <br />
            <sub><b>jepharaujo</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/lost-42">
            <img src="https://avatars.githubusercontent.com/u/202471602?v=4" width="50;" alt="lost-42"/>
            <br />
            <sub><b>lost-42</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/MaoApoot">
            <img src="https://avatars.githubusercontent.com/u/77091068?v=4" width="50;" alt="MaoApoot"/>
            <br />
            <sub><b>MaoApoot</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Q1hangL">
            <img src="https://avatars.githubusercontent.com/u/101320235?v=4" width="50;" alt="Q1hangL"/>
            <br />
            <sub><b>Q1hangL</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/ralfsqual">
            <img src="https://avatars.githubusercontent.com/u/1629939?v=4" width="50;" alt="ralfsqual"/>
            <br />
            <sub><b>ralfsqual</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Shinonome-Ryoko14">
            <img src="https://avatars.githubusercontent.com/u/242201220?v=4" width="50;" alt="Shinonome-Ryoko14"/>
            <br />
            <sub><b>Shinonome-Ryoko14</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/topshihun">
            <img src="https://avatars.githubusercontent.com/u/89700178?v=4" width="50;" alt="topshihun"/>
            <br />
            <sub><b>topshihun</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/xv1rcn">
            <img src="https://avatars.githubusercontent.com/u/86313530?v=4" width="50;" alt="xv1rcn"/>
            <br />
            <sub><b>xv1rcn</b></sub>
        </a>
    </td>
</tr>
<tr>
    <td align="center">
        <a href="https://github.com/yizhinailong">
            <img src="https://avatars.githubusercontent.com/u/119092375?v=4" width="50;" alt="yizhinailong"/>
            <br />
            <sub><b>yizhinailong</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Zlyraz">
            <img src="https://avatars.githubusercontent.com/u/309086313?v=4" width="50;" alt="Zlyraz"/>
            <br />
            <sub><b>Zlyraz</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/wil1jiang">
            <img src="https://avatars.githubusercontent.com/u/48466892?v=4" width="50;" alt="wil1jiang"/>
            <br />
            <sub><b>wil1jiang</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="#">
            <img src="https://github.githubassets.com/images/modules/logos_page/GitHub-Mark.png" width="50;" alt="speak"/>
            <br />
            <sub><b>speak</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/521xueweihan">
            <img src="https://avatars.githubusercontent.com/u/8255800?v=4" width="50;" alt="521xueweihan"/>
            <br />
            <sub><b>521xueweihan</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/Ankali-Aylina">
            <img src="https://avatars.githubusercontent.com/u/109135335?v=4" width="50;" alt="Ankali-Aylina"/>
            <br />
            <sub><b>Ankali-Aylina</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/ExquisiteCore">
            <img src="https://avatars.githubusercontent.com/u/59426890?v=4" width="50;" alt="ExquisiteCore"/>
            <br />
            <sub><b>ExquisiteCore</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/jwaiting">
            <img src="https://avatars.githubusercontent.com/u/39482149?v=4" width="50;" alt="jwaiting"/>
            <br />
            <sub><b>jwaiting</b></sub>
        </a>
    </td>
</tr>
<tr>
    <td align="center">
        <a href="https://github.com/sky-littlestar">
            <img src="https://avatars.githubusercontent.com/u/59217691?v=4" width="50;" alt="sky-littlestar"/>
            <br />
            <sub><b>sky-littlestar</b></sub>
        </a>
    </td>
    <td align="center">
        <a href="https://github.com/tiansongyu">
            <img src="https://avatars.githubusercontent.com/u/22124581?v=4" width="50;" alt="tiansongyu"/>
            <br />
            <sub><b>tiansongyu</b></sub>
        </a>
    </td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
    <td></td>
</tr>
</table>
<!-- thanks-contributors-flag-end -->
