<template>
    <!-- FILTER LIST-->
    <div :class="['filter-list', { compact: isCompareCompact }]">
        <!-- 对比时默认只留已选机型，点「改选」再展开全部标签 -->
        <div class="picked-bar" v-if="isCompareCompact">
            <div class="picked-list">
                <button
                    type="button"
                    class="picked-chip"
                    v-for="name in selectedNames"
                    :key="name"
                    @click="filterTagToggle(name)"
                >{{ shortName(name) }} ×</button>
            </div>
            <button type="button" class="picker-toggle" @click="pickerOpen = !pickerOpen">
                {{ pickerOpen ? '收起机型' : '改选机型' }}
            </button>
            <div class="view-switch">
                <button type="button" :class="{active: viewMode === 'compare'}" @click="setView('compare')">对比表</button>
                <button type="button" :class="{active: viewMode === 'card'}" @click="setView('card')">卡片</button>
            </div>
            <div class="view-3d-button" @click="showModelViewer">3D</div>
        </div>
        <div class="iphone-tag-list" v-show="!isCompareCompact || pickerOpen">
           <div v-for="(iPhoneGroup, index) in iPhoneSeries" :key="index">
               <div :class="['iphone-tag', {active: selectedNames.includes(item.name)}, {'is-new': item.isNew}]"
                    v-for="item in iPhoneGroup.toReversed()" :key="item.name_mini"
                    @click="filterTagToggle(item.name)"
               >
                   <div class="name">{{ item.name_mini }}</div>
                   <div class="year">{{ item.release.substring(0, 4) }}</div>
               </div>
           </div>
        </div>
        <div class="filter-actions" v-if="selectedNames.length > 0 && !isCompareCompact">
            <div class="view-switch" v-if="selectedNames.length >= 2">
                <button type="button" :class="{active: viewMode === 'compare'}" @click="setView('compare')">对比表</button>
                <button type="button" :class="{active: viewMode === 'card'}" @click="setView('card')">卡片</button>
            </div>
            <div class="pick-hint" v-else>再选一台，参数会排成对比表</div>
            <div class="view-3d-button" @click="showModelViewer">
                3D 尺寸对比
            </div>
        </div>
        <ModelViewer
            v-if="showViewer"
            :show="showViewer"
            :model="selectedModel"
            :models="selectedModels"
            @close="showViewer = false"
        />
    </div>
</template>
<script>

import SwitchButton from "@/parts/SwitchButton";
import {iPhoneSeries} from "@/iPhones";
import ModelViewer from "@/components/ModelViewer.vue";

export default {
    name: "FilterList",
    components: {
        SwitchButton,
        ModelViewer
    },
    emits: ['updateShowingDevices', 'changeView'],
    props: {
        iPhonesOrigin: {
            type: Array,
            default: []
        },
        viewMode: {
            type: String,
            default: 'compare'
        }
    },
    data(){
        return {
            iPhoneSeries,
            selectedNames: [],
            showViewer: false,
            pickerOpen: false
        }
    },
    computed: {
        selectedModel() {
            if (this.selectedNames.length > 0) {
                return this.iPhonesOrigin.find(iphone => iphone.name === this.selectedNames[0]);
            }
            return null;
        },
        selectedModels() {
            return this.selectedNames.map(name =>
                this.iPhonesOrigin.find(iphone => iphone.name === name)
            ).filter(Boolean);
        },
        isCompareCompact() {
            return this.viewMode === 'compare' && this.selectedNames.length >= 2
        }
    },
    methods: {
        // 筛选手机信息
        filterTagToggle(deviceName) {
            if (this.selectedNames.includes(deviceName)) {
                this.selectedNames.splice(this.selectedNames.indexOf(deviceName), 1)
            } else {
                this.selectedNames.push(deviceName)
            }
            this.$emit('updateShowingDevices', this.selectedNames)
        },
        showModelViewer() {
            this.showViewer = true;
        },
        // 2 台及以上时，在对比表和原来的卡片之间切换
        setView(mode) {
            this.$emit('changeView', mode)
            if (mode === 'compare') this.pickerOpen = false
        },
        shortName(name) {
            const phone = this.iPhonesOrigin.find(item => item.name === name)
            return phone ? phone.name_mini : name
        }
    }
}
</script>

<style lang="scss">
@import "src/scss/plugin";

.filter-list{
    background-color: $bg-highlight;
    padding: 20px 30px 20px;
    display: flex;
    flex-direction: column;
    align-items: center;
    border-bottom: 1px solid $color-border;

    .filter-actions {
        margin-top: 15px;
        display: flex;
        align-items: center;
        justify-content: center;
        gap: 10px;
        flex-wrap: wrap;
    }
    .pick-hint {
        font-size: 13px;
        color: $text-comment;
    }
    .view-switch {
        display: flex;
        border: 1px solid $color-border;
        border-radius: 4px;
        overflow: hidden;
        button {
            border: 0;
            background: white;
            color: $text-main;
            padding: 8px 14px;
            cursor: pointer;
            font-size: 14px;
            &.active {
                background: #333;
                color: white;
            }
        }
    }
    .view-3d-button {
        padding: 8px 16px;
        background-color: #4CAF50;
        color: white;
        border-radius: 4px;
        cursor: pointer;
        display: flex;
        align-items: center;
        gap: 8px;
        transition: background-color 0.3s;

        &:hover {
            background-color: #45a049;
        }

        i {
            font-size: 16px;
        }
    }

    .iphone-tag-list{
        @include border-radius(10px);
        max-width: 1440px;
        display: flex;
        justify-content: center;
        flex-flow: row wrap;
        padding: 10px;
        .iphone-tag{
            display: flex;
            flex-flow: row nowrap;
            justify-content: space-between;
            align-items: center;
            min-width: 50px;
            border: 1px solid $color-border;
            font-family: "Galvji", sans-serif;
            background-color: white;
            white-space: nowrap;
            margin-bottom: 5px;
            cursor: pointer;
            padding: 3px 8px;
            margin-right: 5px;
            @include border-radius(3px);
            &.is-new{
                background: linear-gradient(to top right, lighten($cyan, 50%), white);
            }
            .name{
                line-height: 1.3;
                font-size: 13px;
                margin-right: 10px;
                color: $text-main;
            }
            .year{
                line-height: 1;
                color: $text-comment;
                font-size: 10px;
            }
            &:hover{
                background-color: $bg-highlight;
                .name{
                    color: $text-main;
                }
                .year{
                    color: $text-comment;
                }
            }
            &.active{
                background-color: #6a7282;
                border-color: transparent;
                .name{
                    color: white;
                }
                .year{
                    color: white;
                }
                &.is-new{
                    background: #6a7282!important;
                }
            }
        }
    }
    // 对比时压缩筛选区，把高度留给表格
    &.compact {
        padding: 6px 12px;
        .iphone-tag-list {
            padding: 6px 0 0;
            .iphone-tag {
                margin-bottom: 3px;
                margin-right: 3px;
                padding: 1px 6px;
                .name { font-size: 12px; margin-right: 6px; }
                .year { font-size: 9px; }
            }
        }
        .view-switch button {
            padding: 5px 10px;
            font-size: 12px;
        }
        .view-3d-button {
            padding: 5px 10px;
            font-size: 12px;
        }
    }
    .picked-bar {
        width: 100%;
        max-width: 1440px;
        display: flex;
        align-items: center;
        gap: 8px;
        flex-wrap: wrap;
    }
    .picked-list {
        display: flex;
        flex-wrap: wrap;
        gap: 4px;
        flex: 1;
        min-width: 0;
    }
    .picked-chip,
    .picker-toggle {
        border: 1px solid $color-border;
        background: white;
        color: $text-main;
        border-radius: 3px;
        cursor: pointer;
        font-size: 12px;
        line-height: 1;
        padding: 5px 8px;
    }
    .picked-chip {
        background: #6a7282;
        border-color: transparent;
        color: white;
    }
}

@media (max-width: 768px){
    .filter-list{
        .iphone-tag-list{
            justify-content: flex-start;
            > div{
                width: 100%;
                display: flex;
                flex-flow: row nowrap;
            }
            .iphone-tag{
                font-size: 14px;
                padding: 5px 10px;
                @include border-radius(6px);
            }
        }
    }
}

@media (prefers-color-scheme: dark) {
    .filter-list{
        border-bottom-color: $dark-border;
        background-color: $dark-bg;
        .view-switch {
            border-color: $dark-border;
        }
        .view-switch button {
            background: $dark-bg;
            color: $dark-text-title;
            &.active {
                background: white;
                color: black;
            }
        }
        .pick-hint {
            color: $dark-text-subtitle;
        }
        .picker-toggle {
            background: $dark-bg;
            color: $dark-text-title;
            border-color: $dark-border;
        }
        .iphone-tag-list{
            .iphone-tag{
                border-color: $dark-border;
                color: $dark-text;
                background-color: $dark-bg;
                .name{
                    color: $dark-text-title;
                }
                .year{
                    color: $dark-text-title;
                }
                &.is-new{
                    background: linear-gradient(to top right, transparentize($cyan, 0.95), transparentize(white, 0.95));
                }
                &:hover{
                    background-color: $dark-bg-highlight;
                    .name{
                        color: $dark-text-title;
                    }
                    .year{
                        color: $dark-text-title;
                    }
                }
                &.active{
                    background-color: white;
                    &.is-new{
                        background: white !important;
                    }
                    .name{
                        color: black;
                    }
                    .year{
                        color: black;
                    }
                }
            }
        }
    }
}
</style>

