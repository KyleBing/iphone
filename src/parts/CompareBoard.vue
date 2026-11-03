<template>
    <div class="compare-board">
        <div class="compare-toolbar">
            <div class="group-switch">
                <button
                    type="button"
                    v-for="group in specGroups"
                    :key="group.id"
                    :class="['group-chip', {active: activeGroupIds.includes(group.id)}]"
                    @click="toggleGroup(group.id)"
                >{{ group.name }}</button>
            </div>
            <div class="toolbar-side">
                <button
                    v-if="diffOnly && hiddenSameCount"
                    type="button"
                    class="hide-count"
                    @click="diffOnly = false"
                >藏 {{ hiddenSameCount }} 项相同</button>
                <button
                    type="button"
                    :class="['diff-toggle', {active: diffOnly}]"
                    title="绿底为更优数值：跑分、内存、亮度、密度、刷新率、电池、存储、防水取高，重量和厚度取低"
                    @click="toggleDiff"
                >{{ diffOnly ? '只看差异' : '全部参数' }}</button>
            </div>
        </div>

        <div v-if="!visibleGroups.length" class="compare-empty">
            这几台在已选分组里没有差异。
            <button type="button" @click="diffOnly = false">显示全部参数</button>
        </div>

        <div v-else class="compare-scroll">
            <table>
                <thead>
                    <tr>
                        <th class="sticky-col corner">
                            <div class="corner-count">{{ phones.length }} 款</div>
                            <div class="corner-label">参数</div>
                        </th>
                        <th
                            v-for="(phone, index) in phones"
                            :key="phone.name"
                            :class="['device', { 'is-col': hoverCol === index }]"
                            @mouseenter="hoverCol = index"
                            @mouseleave="hoverCol = -1"
                        >
                            <button type="button" class="remove" title="移出对比" @click="removePhone(phone.name)">×</button>
                            <div class="device-pic">
                                <img :src="phone.pic" :alt="phone.name">
                            </div>
                            <div :class="['device-name', { 'is-new': phone.isNew }]">{{ phone.name_short || phone.name }}</div>
                            <div class="device-date">{{ phone.release }}</div>
                        </th>
                    </tr>
                </thead>
                <tbody>
                    <template v-for="group in visibleGroups" :key="group.id">
                        <tr class="group-row">
                            <th class="sticky-col">{{ group.name }}</th>
                            <td
                                v-for="(phone, index) in phones"
                                :key="phone.name"
                                :class="{ 'is-col': hoverCol === index }"
                            ></td>
                        </tr>
                        <tr v-for="row in group.rows" :key="row.id">
                            <th class="sticky-col row-label">{{ row.label }}</th>
                            <td
                                v-for="(cell, index) in row.cells"
                                :key="phones[index].name"
                                :class="{
                                    'is-best': row.best[index],
                                    'is-col': hoverCol === index
                                }"
                                @mouseenter="hoverCol = index"
                                @mouseleave="hoverCol = -1"
                            >
                                <template v-if="cell.kind === 'text'">
                                    <div class="cell-text">{{ cell.text }}<span v-if="row.best[index]" class="best-mark">优</span></div>
                                    <div class="cell-sub" v-if="cell.sub">{{ cell.sub }}</div>
                                </template>
                                <template v-else-if="cell.kind === 'lines'">
                                    <div class="cell-line" v-for="(line, lineIndex) in cell.lines" :key="lineIndex">{{ line }}</div>
                                    <span v-if="row.best[index]" class="best-mark">优</span>
                                </template>
                                <template v-else-if="cell.kind === 'score'">
                                    <div class="score-line">
                                        <div class="score-track">
                                            <div class="score-fill" :style="{ width: (cell.percent * 100) + '%' }"></div>
                                        </div>
                                        <span class="score-num">{{ cell.text }}</span>
                                        <span v-if="row.best[index]" class="best-mark">优</span>
                                    </div>
                                </template>
                                <template v-else-if="cell.kind === 'colors'">
                                    <div class="color-row" v-if="cell.colors.length">
                                        <span
                                            class="swatch"
                                            v-for="colorItem in cell.colors"
                                            :key="colorItem.name + colorItem.color"
                                            :title="colorItem.name"
                                            :style="{ background: colorItem.color }"
                                        ></span>
                                    </div>
                                    <div v-else class="cell-text">—</div>
                                </template>
                                <template v-else-if="cell.kind === 'chips'">
                                    <div class="chip-row">
                                        <span class="chip" v-for="(chip, chipIndex) in cell.chips" :key="chipIndex">{{ chip }}</span>
                                    </div>
                                </template>
                            </td>
                        </tr>
                    </template>
                </tbody>
            </table>
        </div>
    </div>
</template>

<script>
// 对比表的行定义。rank 给出可比较的数字，higher 为 false 时数值更小更好。
const SPEC_GROUPS = [
    {
        id: 'perf',
        name: '性能',
        rows: [
            {
                id: 'cpu',
                label: 'CPU',
                render(phone) {
                    const cpu = phone.cpu || {}
                    const rate = cpu.rate ? `${cpu.rate}GHz ×${cpu.core}` : ''
                    return textCell([cpu.model, rate].filter(Boolean).join('  '))
                }
            },
            {
                id: 'gpu',
                label: 'GPU',
                render(phone) {
                    const gpu = phone.gpu || {}
                    const name = [gpu.model, gpu.core ? `× ${gpu.core}` : ''].filter(Boolean).join(' ')
                    return textCell(name)
                }
            },
            {
                id: 'memory',
                label: '内存',
                higher: true,
                rank(phone) {
                    return maxNumber((phone.memory || []).map(item => parseFloat(item.size)))
                },
                render(phone) {
                    const lines = (phone.memory || []).map(item => `${item.size}GB${item.type ? ' ' + item.type : ''}`)
                    return linesCell(lines)
                }
            },
            {
                id: 'single',
                label: '单核',
                bar: true,
                higher: true,
                rank: scoreOf('single'),
                render: scoreCell('single')
            },
            {
                id: 'multi',
                label: '多核',
                bar: true,
                higher: true,
                rank: scoreOf('multi'),
                render: scoreCell('multi')
            },
            {
                id: 'hardware',
                label: '硬件',
                render(phone) {
                    return textCell(phone.hardwareName)
                }
            }
        ]
    },
    {
        id: 'screen',
        name: '屏幕',
        rows: [
            {
                id: 'screen-size',
                label: '尺寸',
                render(phone) {
                    const size = phone.screen && phone.screen.size
                    return textCell(size ? `${size}"` : '')
                }
            },
            {
                id: 'panel',
                label: '面板',
                render(phone) {
                    return textCell(phone.screen && phone.screen.type)
                }
            },
            {
                id: 'resolution',
                label: '分辨率',
                higher: true,
                rank(phone) {
                    const screen = phone.screen || {}
                    if (!screen.width || !screen.height) return null
                    return screen.width * screen.height
                },
                render(phone) {
                    const screen = phone.screen || {}
                    if (!screen.width || !screen.height) return textCell('')
                    return textCell(`${screen.width} × ${screen.height}`)
                }
            },
            {
                id: 'density',
                label: '密度',
                higher: true,
                rank(phone) {
                    return positiveNumber(phone.screen && phone.screen.density)
                },
                render(phone) {
                    const density = phone.screen && phone.screen.density
                    return textCell(density ? `${density} ppi` : '')
                }
            },
            {
                id: 'refresh',
                label: '刷新率',
                higher: true,
                rank(phone) {
                    return maxNumberInText(phone.screen && phone.screen.refreshRate)
                },
                render(phone) {
                    const rate = phone.screen && phone.screen.refreshRate
                    return textCell(rate ? `${rate} Hz` : '')
                }
            },
            {
                id: 'brightness',
                label: '亮度',
                higher: true,
                rank(phone) {
                    return maxNumberInText(phone.screen && phone.screen.brightness)
                },
                render(phone) {
                    const brightness = phone.screen && phone.screen.brightness
                    return textCell(brightness ? `${brightness} 尼特` : '')
                }
            },
            {
                id: 'hdr',
                label: 'HDR',
                render(phone) {
                    const hdr = phone.screen && phone.screen.hdr
                    return textCell(hdr ? String(hdr) : '')
                }
            },
            {
                id: 'touch3d',
                label: '3D Touch',
                render(phone) {
                    const screen = phone.screen || {}
                    return textCell(screen.touch3D ? '有' : '无')
                }
            }
        ]
    },
    {
        id: 'body',
        name: '机身',
        rows: [
            {
                id: 'dimension',
                label: '尺寸',
                render(phone) {
                    if (!phone.height) return textCell('')
                    return textCell(`${phone.height} × ${phone.width} × ${phone.thickness} mm`)
                }
            },
            {
                id: 'weight',
                label: '重量',
                higher: false,
                rank(phone) {
                    return positiveNumber(phone.weight)
                },
                render(phone) {
                    return textCell(phone.weight ? `${phone.weight} g` : '')
                }
            },
            {
                id: 'thickness',
                label: '厚度',
                higher: false,
                rank(phone) {
                    return positiveNumber(phone.thickness)
                },
                render(phone) {
                    return textCell(phone.thickness ? `${phone.thickness} mm` : '')
                }
            },
            {
                id: 'material',
                label: '材质',
                render(phone) {
                    return textCell(phone.frameMaterial)
                }
            },
            {
                id: 'colors',
                label: '颜色',
                render(phone) {
                    const colors = phone.colors || []
                    if (!colors.length) return textCell('')
                    return {
                        kind: 'colors',
                        colors,
                        sig: colors.map(item => item.color).join(',')
                    }
                }
            }
        ]
    },
    {
        id: 'camera',
        name: '影像',
        rows: [
            {
                id: 'back',
                label: '后置',
                render(phone) {
                    return linesCell(cameraLines(phone, 'back'))
                }
            },
            {
                id: 'front',
                label: '前置',
                render(phone) {
                    return linesCell(cameraLines(phone, 'front'))
                }
            }
        ]
    },
    {
        id: 'power',
        name: '续航',
        rows: [
            {
                id: 'battery',
                label: '电池',
                higher: true,
                rank(phone) {
                    return maxNumber((phone.battery || []).map(item => parseFloat(item.mah)))
                },
                render(phone) {
                    const lines = (phone.battery || []).map(item => {
                        const parts = []
                        if (item.name) parts.push(item.name)
                        if (item.mah) parts.push(`${item.mah} mAh`)
                        if (item.wh) parts.push(`${item.wh} Wh`)
                        return parts.join(' ')
                    }).filter(Boolean)
                    return linesCell(lines)
                }
            },
            {
                id: 'charge',
                label: '充电',
                render(phone) {
                    const lines = (phone.charge || []).map(item => [item.name, item.power].filter(Boolean).join(' '))
                    return linesCell(lines)
                }
            },
            {
                id: 'port',
                label: '接口',
                render(phone) {
                    return textCell(phone.port)
                }
            },
            {
                id: 'water',
                label: '防水',
                higher: true,
                rank(phone) {
                    const value = phone.waterResistant && phone.waterResistant.value
                    const matched = String(value || '').match(/(\d+)/)
                    return matched ? Number(matched[1]) : null
                },
                render(phone) {
                    const water = phone.waterResistant || {}
                    if (!water.value) return textCell('')
                    const extra = water.waterDepth ? `水下 ${water.waterDepth} 米 / ${water.timeHold} 分钟` : ''
                    return textCell(water.value, extra)
                }
            }
        ]
    },
    {
        id: 'link',
        name: '连接',
        rows: [
            {
                id: 'storage',
                label: '存储',
                higher: true,
                rank(phone) {
                    return maxNumber((phone.storage || []).map(item => Number(item)))
                },
                render(phone) {
                    return chipsCell((phone.storage || []).map(formatStorage))
                }
            },
            {
                id: 'sim',
                label: 'SIM',
                render(phone) {
                    const lines = (phone.sim || []).map(item => [item.name, item.type].filter(Boolean).join(' '))
                    return linesCell(lines)
                }
            },
            {
                id: 'network',
                label: '网络',
                render(phone) {
                    return chipsCell(phone.network)
                }
            },
            {
                id: 'connectivity',
                label: '无线',
                render(phone) {
                    return chipsCell(phone.connectivity)
                }
            },
            {
                id: 'unlock',
                label: '解锁',
                render(phone) {
                    return chipsCell(phone.unlockMethod)
                }
            }
        ]
    },
    {
        id: 'system',
        name: '系统',
        rows: [
            {
                id: 'os',
                label: '系统',
                render(phone) {
                    const os = phone.os || {}
                    return textCell([os.init, os.last ? `→ ${os.last}` : ''].filter(Boolean).join(' '))
                }
            },
            {
                id: 'models',
                label: '型号',
                render(phone) {
                    const chips = (phone.models || []).map(item => [item.name, item.type].filter(Boolean).join(' '))
                    return chipsCell(chips)
                }
            }
        ]
    }
]

function textCell(text, sub) {
    const main = text ? String(text) : '—'
    const extra = sub || ''
    return { kind: 'text', text: main, sub: extra, sig: `${main}|${extra}` }
}

function linesCell(lines) {
    const clean = (lines || []).filter(Boolean)
    if (!clean.length) return textCell('')
    return { kind: 'lines', lines: clean, sig: clean.join('|') }
}

function chipsCell(chips) {
    const clean = (chips || []).filter(Boolean)
    if (!clean.length) return textCell('')
    return { kind: 'chips', chips: clean, sig: clean.join('|') }
}

function scoreOf(key) {
    return function (phone) {
        const score = phone.geekbenchScore && phone.geekbenchScore[key]
        return positiveNumber(score)
    }
}

function scoreCell(key) {
    return function (phone) {
        const score = phone.geekbenchScore && phone.geekbenchScore[key]
        return { kind: 'score', text: score ? String(score) : '—', percent: 0, sig: String(score || '') }
    }
}

function positiveNumber(value) {
    const number = parseFloat(value)
    if (!isFinite(number) || number === 0) return null
    return number
}

function maxNumber(list) {
    const numbers = (list || []).map(positiveNumber).filter(item => item !== null)
    if (!numbers.length) return null
    return Math.max(...numbers)
}

// 从 "1 ~ 120"、"1000~2000" 这类区间里取峰值来比大小
function maxNumberInText(text) {
    if (text == null || text === '') return null
    const matched = String(text).match(/\d+(\.\d+)?/g)
    if (!matched) return null
    return Math.max(...matched.map(Number))
}

function formatStorage(raw) {
    const number = Number(raw)
    if (Number.isNaN(number)) return String(raw)
    if (number >= 1000) {
        const tb = number / 1024
        return (tb % 1 === 0 ? String(tb) : tb.toFixed(1)) + 'TB'
    }
    return number + 'GB'
}

function lensLine(lens) {
    if (!lens) return ''
    const bits = [lens.name, lens.pixelCount, lens.aperture, lens.focal, lens.zoomRate].filter(Boolean)
    if (!lens.pixelCount && lens.model) bits.push(lens.model)
    return bits.join(' · ')
}

function cameraLines(phone, side) {
    const cameras = phone.cameras || {}
    if (side === 'front') {
        return cameras.front ? [lensLine(cameras.front)] : []
    }
    return (cameras.back || []).map(lensLine).filter(Boolean)
}

// 有差异时，标出数值更优的格子；并列最优都标，缺数据的不参与
function bestFlags(ranks, higher) {
    const present = ranks.filter(value => value !== null)
    if (present.length < 2) return ranks.map(() => false)
    if (present.every(value => value === present[0])) return ranks.map(() => false)
    const target = higher ? Math.max(...present) : Math.min(...present)
    return ranks.map(value => value === target)
}

export default {
    name: 'CompareBoard',
    props: {
        iphones: {
            type: Array,
            default: () => []
        }
    },
    emits: ['remove'],
    data() {
        return {
            specGroups: SPEC_GROUPS,
            activeGroupIds: SPEC_GROUPS.map(group => group.id),
            diffOnly: true,
            hoverCol: -1
        }
    },
    computed: {
        phones() {
            return (this.iphones || []).filter(phone => phone && phone.name)
        },
        builtGroups() {
            return SPEC_GROUPS.map(group => ({
                id: group.id,
                name: group.name,
                rows: group.rows.map(row => this.decorateRow(row))
            }))
        },
        hiddenSameCount() {
            return this.builtGroups.reduce((count, group) => {
                if (!this.activeGroupIds.includes(group.id)) return count
                return count + group.rows.filter(row => row.same).length
            }, 0)
        },
        visibleGroups() {
            return this.builtGroups
                .filter(group => this.activeGroupIds.includes(group.id))
                .map(group => ({
                    ...group,
                    rows: group.rows.filter(row => !this.diffOnly || !row.same)
                }))
                .filter(group => group.rows.length)
        }
    },
    methods: {
        // 补上「是否相同」和「谁更优」，跑分行的进度条按当前这几台里的最高分拉满
        decorateRow(row) {
            const cells = this.phones.map(phone => row.render(phone))
            const ranks = this.phones.map(phone => row.rank ? row.rank(phone) : null)
            if (row.bar) {
                const max = Math.max(...ranks.filter(value => value !== null), 0)
                cells.forEach((cell, index) => {
                    cell.percent = max ? (ranks[index] || 0) / max : 0
                })
            }
            const same = cells.every(cell => cell.sig === cells[0].sig)
            return {
                id: row.id,
                label: row.label,
                cells,
                best: row.rank ? bestFlags(ranks, row.higher !== false) : cells.map(() => false),
                same
            }
        },
        // 分组可多选，但至少留一组，避免表被点空
        toggleGroup(id) {
            if (this.activeGroupIds.includes(id)) {
                if (this.activeGroupIds.length === 1) return
                this.activeGroupIds = this.activeGroupIds.filter(item => item !== id)
            } else {
                this.activeGroupIds = this.activeGroupIds.concat(id)
            }
        },
        toggleDiff() {
            this.diffOnly = !this.diffOnly
        },
        // 移出这一列，由外面同步取消筛选标签
        removePhone(name) {
            this.$emit('remove', name)
        }
    }
}
</script>

<style scoped lang="scss">
@import "src/scss/plugin";

.compare-board {
    background: white;
    display: flex;
    flex-direction: column;
    min-height: 0;
    padding: 6px 12px 8px;
}

.compare-toolbar {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 8px;
    flex-wrap: wrap;
    flex-shrink: 0;
    margin-bottom: 6px;
}

.toolbar-side {
    display: flex;
    align-items: center;
    gap: 8px;
}

.group-switch {
    display: flex;
    flex-wrap: wrap;
    gap: 4px;
}

.group-chip,
.diff-toggle,
.hide-count,
.compare-empty button {
    border: 1px solid $color-border;
    background: white;
    color: $text-main;
    border-radius: 3px;
    cursor: pointer;
    font-size: 12px;
    line-height: 1;
    padding: 5px 8px;
}

.group-chip.active,
.diff-toggle.active {
    background: #333;
    border-color: #333;
    color: white;
}

.hide-count {
    color: $cyan;
    border-color: transparentize($cyan, 0.5);
}

.compare-empty {
    padding: 32px 12px;
    text-align: center;
    color: $text-subtitle;
    font-size: 13px;
    button {
        margin-left: 8px;
    }
}

.compare-scroll {
    flex: 1;
    min-height: 0;
    overflow: auto;
    border: 1px solid $color-border;
    border-radius: 8px;
}

table {
    border-collapse: separate;
    border-spacing: 0;
    width: 100%;
    table-layout: fixed;
    font-family: "Galvji", "PingFang SC", sans-serif;
}

th, td {
    border-bottom: 1px solid $bg-highlight;
    border-right: 1px solid $bg-highlight;
    background: white;
    text-align: left;
    vertical-align: middle;
}

thead th {
    position: sticky;
    top: 0;
    z-index: 2;
    background: white;
    box-shadow: inset 0 -1px 0 $color-border;
}

.sticky-col {
    position: sticky;
    left: 0;
    z-index: 1;
    width: 56px;
    background: white;
    box-shadow: inset -1px 0 0 $color-border;
}

thead .sticky-col {
    z-index: 3;
}

.corner {
    vertical-align: bottom;
    padding: 6px 8px;
    .corner-count {
        font-size: 11px;
        color: $text-comment;
    }
    .corner-label {
        margin-top: 2px;
        font-size: 12px;
        color: $text-main;
    }
}

.device {
    min-width: 140px;
    padding: 6px 8px 4px;
    text-align: center;
    vertical-align: bottom;
}

.device-pic {
    height: 36px;
    display: flex;
    align-items: flex-end;
    justify-content: center;
    img {
        max-height: 36px;
        max-width: 32px;
        object-fit: contain;
    }
}

.device-name {
    margin-top: 2px;
    font-size: 13px;
    font-weight: bold;
    color: $text-main;
    white-space: nowrap;
    overflow: hidden;
    text-overflow: ellipsis;
    &.is-new {
        background-image: linear-gradient(90deg, #2ca2b4, #5598de 24%, #7f87ff 45%, #f65aad 76%, #ec3d43);
        -webkit-background-clip: text;
        background-clip: text;
        -webkit-text-fill-color: transparent;
    }
}

.device-date {
    margin-top: 1px;
    font-size: 11px;
    color: $text-subtitle;
}

.remove {
    float: right;
    width: 16px;
    height: 16px;
    border: 0;
    border-radius: 8px;
    background: $bg-highlight;
    color: $text-subtitle;
    cursor: pointer;
    line-height: 16px;
    font-size: 12px;
    &:hover {
        background: $magenta;
        color: white;
    }
}

.group-row th,
.group-row td {
    background: #f4f4f5;
    padding: 3px 8px;
    font-size: 11px;
    font-weight: 700;
    letter-spacing: 0.04em;
    color: $text-main;
}

.row-label {
    padding: 4px 8px;
    font-size: 12px;
    font-weight: 500;
    color: $text-subtitle;
    vertical-align: middle;
}

td {
    position: relative;
    padding: 4px 8px;
    font-size: 12px;
    color: $text-main;
    line-height: 1.35;
}

td.is-best {
    background: rgba(0, 181, 107, 0.12);
}

td.is-col,
th.is-col {
    box-shadow: inset 0 0 0 999px rgba(4, 187, 220, 0.06);
}

.best-mark {
    display: inline-block;
    margin-left: 4px;
    padding: 0 3px;
    border-radius: 2px;
    background: rgba(0, 181, 107, 0.16);
    font-size: 10px;
    font-weight: 700;
    line-height: 1.3;
    color: $green;
    vertical-align: 1px;
}

.cell-sub,
.cell-line {
    color: $text-subtitle;
    font-size: 11px;
}

.cell-text {
    font-weight: 600;
}

.cell-line + .cell-line {
    margin-top: 1px;
}

.score-line {
    display: flex;
    align-items: center;
    gap: 6px;
}

.score-track {
    flex: 1;
    height: 4px;
    border-radius: 2px;
    background: $bg-highlight;
    overflow: hidden;
}

.score-fill {
    height: 100%;
    border-radius: 2px;
    background: $gradient-bg-green;
}

.score-num {
    min-width: 36px;
    font-variant-numeric: tabular-nums;
    font-weight: 700;
}

.color-row,
.chip-row {
    display: flex;
    flex-wrap: wrap;
    gap: 3px;
}

.swatch {
    width: 10px;
    height: 18px;
    border-radius: 2px;
    border: 1px solid rgba(0, 0, 0, 0.12);
}

.chip {
    padding: 0 5px;
    border-radius: 2px;
    background: $bg-highlight;
    color: $text-value;
    font-size: 11px;
    line-height: 1.6;
}

@media (max-width: 768px) {
    .compare-board {
        padding: 6px 8px 8px;
    }
    .device {
        min-width: 120px;
    }
}

@media (prefers-color-scheme: dark) {
    .compare-board {
        background: $dark-bg;
    }
    .group-chip,
    .diff-toggle,
    .hide-count,
    .compare-empty button {
        background: $dark-bg;
        color: $dark-text-title;
        border-color: $dark-border;
    }
    .group-chip.active,
    .diff-toggle.active {
        background: white;
        color: black;
        border-color: white;
    }
    .compare-empty,
    .corner-count,
    .device-date,
    .row-label,
    .cell-sub,
    .cell-line {
        color: $dark-text-subtitle;
    }
    th, td, .sticky-col, thead th {
        background: $dark-bg;
        color: $dark-text-title;
        border-color: $dark-border;
    }
    .group-row th,
    .group-row td {
        background: $dark-bg-highlight;
        color: $dark-text-title;
    }
    .device-name {
        color: $dark-text-title;
    }
    .device-pic img {
        background: white;
        border-radius: 8px;
    }
    .remove {
        background: $dark-bg-highlight;
        color: $dark-text;
    }
    .chip,
    .score-track {
        background: $dark-bg-highlight;
        color: $dark-text;
    }
    td.is-best {
        background: rgba(0, 181, 107, 0.22);
    }
    .compare-scroll {
        border-color: $dark-border;
    }
}
</style>
