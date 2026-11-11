<template>
  <div class="monitor-wrap" @click="closeContextMenu">
    <div class="monitor-title">{{ vcConfigName }} 参数趋势图对比</div>
    <div class="container-chart" v-loading="chartLoading">
      <ParamTrendCompareChart
        ref="chartRef"
        v-if="!chartLoading"
        :data="timeDataList"
        :legendSelected="false"
        :referenceParamCode="referenceParamCode"
        :selectedParamCodes="selectedParamCodes"
        :mainAxisMin="referenceAxisMin"
        :mainAxisMax="referenceAxisMax"
        :mode="chartMode"
        class="line-graph"
      >
        <template #header>
          <el-radio-group
            :model-value="chartMode"
            size="small"
            class="chart-operate0"
            @change="handleModeChange"
          >
            <el-radio-button value="trend">趋势对比</el-radio-button>
            <el-radio-button value="raw">原始值</el-radio-button>
          </el-radio-group>
          <el-select
            v-model="programId"
            placeholder="查询范围"
            class="chart-operate3"
            @change="handleAlarmChange"
          >
            <el-option
              v-for="item in proparamList || []"
              :key="item.id"
              :label="item.vcConfigName"
              :value="item.id"
            />
          </el-select>
          <!-- class="chart-select" -->
          <el-select
            v-model="selectTime"
            placeholder="查询范围"
            class="chart-operate2"
            style="width: 100px"
            @change="handleTimeChange"
          >
            <el-option
              v-for="item in timeOptions"
              :key="item"
              :label="item"
              :value="item"
            />
          </el-select>
          <el-dropdown
            class="chart-operate1"
            @command="(command) => handleCommand(command, index)"
          >
            <el-button :icon="Operation" circle />
            <template #dropdown>
              <el-dropdown-menu>
                <el-dropdown-item command="refresh"> 刷新 </el-dropdown-item>
                <el-dropdown-item command="saveAsImage">
                  下载趋势图
                </el-dropdown-item>
                <el-dropdown-item
                  command="setAxis"
                  :disabled="!referenceParamCode"
                >
                  参考坐标系设置
                </el-dropdown-item>
                <!-- <el-dropdown-item command="loadMainParam">
                  加载主坐标阈值
                </el-dropdown-item> -->
              </el-dropdown-menu>
            </template>
          </el-dropdown>
        </template>

        <!-- <template #footer>
          <el-select
            v-model="selectTime"
            placeholder="查询范围"
            class="chart-select"
            style="width: 100px"
            @change="handleTimeChange"
          >
            <el-option
              v-for="item in timeOptions"
              :key="item"
              :label="item"
              :value="item"
            />
          </el-select>
        </template> -->
      </ParamTrendCompareChart>
      <div v-if="!timeDataList || !timeDataList.length" class="empty">
        <div class="empty-container">
          <!-- 原项目图片资源不存在，先注释： -->
          <!-- <img src="@/assets/image/iconEmpty.svg" alt="暂无数据" /> -->
          <p>暂无数据</p>
        </div>
      </div>
    </div>
    <div class="table" ref="tabContainer">
      <div class="param-list-title">参数清单</div>
      <div class="compare-toolbar">
        <el-select
          v-model="pendingParamCodes"
          multiple
          filterable
          clearable
          collapse-tags
          placeholder="选择要添加对比的参数"
          class="compare-select"
        >
          <el-option
            v-for="item in paramList"
            :key="item.paramCode"
            :label="`${item.paramCode} ${item.paramName || ''}`"
            :value="item.paramCode"
            :disabled="comparisonParamCodes.includes(item.paramCode)"
          />
        </el-select>
        <el-button type="primary" @click="handleAddComparisonParams">
          添加参数对比
        </el-button>
        <span class="compare-count">
          已添加 {{ comparisonParamCodes.length }}/20，图表显示
          {{ selectedParamCodes.length }}/5
        </span>
      </div>
      <div class="compare-title">对比参数</div>
      <div v-if="comparisonParams.length" class="system-list compare-list">
        <div
          v-for="item in comparisonParams"
          :key="item.paramCode"
          class="compare-item"
        >
          <div
            :class="[
              'mosaic-box',
              selectedParamCodes.includes(item.paramCode)
                ? 'mosaic-box-selected'
                : 'mosaic-box-unselected',
            ]"
            :title="item.paramName || item.paramCode"
            @click="toggleComparisonParam(item.paramCode)"
            @contextmenu.prevent="showContextMenu($event, item, true)"
          >
            {{ item.paramCode }}
          </div>
          <div class="compare-range">
            <span>
              {{ chartMode === "trend" ? "0%=" : "最小值="
              }}{{ formatRangeValue(item.min, item.paramUnit) }}
            </span>
            <span>
              {{ chartMode === "trend" ? "100%=" : "最大值="
              }}{{ formatRangeValue(item.max, item.paramUnit) }}
            </span>
          </div>
        </div>
      </div>
    </div>
    <ContextMenu
      v-if="showMenu"
      :items="menuItems"
      :position="menuPosition"
      @select="handleContextMenuSelect"
    />

    <el-drawer
      v-model="paramDetailShow"
      title="参数信息"
      size="420px"
      append-to-body
      destroy-on-close
      @closed="paramDetailClose"
    >
      <div class="detail-body">
        <el-descriptions
          v-if="paramDetailData"
          :column="1"
          border
          label-width="110px"
        >
          <el-descriptions-item label="参数编码">
            {{ paramDetailData.paramCode }}
          </el-descriptions-item>
          <el-descriptions-item label="参数名称">
            {{ paramDetailData.paramName || "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="所属阶段">
            第{{ paramDetailData.stageOrder }}阶段
          </el-descriptions-item>
          <el-descriptions-item label="参数单位">
            {{ paramDetailData.paramUnit || "无" }}
          </el-descriptions-item>
          <el-descriptions-item label="参考值">
            {{ paramDetailData.baseline ?? "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="上下限">
            {{ paramDetailData.lowerLimit ?? "-" }} ~
            {{ paramDetailData.upperLimit ?? "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="报警状态">
            <el-tag :type="paramDetailData.hasAlarm ? 'danger' : 'success'">
              {{ paramDetailData.hasAlarm ? "报警" : "正常" }}
            </el-tag>
          </el-descriptions-item>
          <el-descriptions-item label="参数说明">
            {{ paramDetailData.description || "-" }}
          </el-descriptions-item>
        </el-descriptions>
        <el-empty v-else description="暂无参数信息" :image-size="72" />
      </div>
    </el-drawer>

    <el-drawer
      v-model="programDetailShow"
      title="方案配置"
      size="620px"
      append-to-body
      destroy-on-close
      @closed="programDetailClose"
    >
      <div v-if="currentProgram" class="detail-body program-detail">
        <el-descriptions :column="2" border label-width="96px">
          <el-descriptions-item label="方案名称" :span="2">
            {{ currentProgram.vcConfigName }}
          </el-descriptions-item>
          <el-descriptions-item label="方案ID">
            {{ currentProgram.id }}
          </el-descriptions-item>
          <el-descriptions-item label="规程编码">
            {{ currentProgram.procedureCode || procedureId || "-" }}
          </el-descriptions-item>
          <el-descriptions-item label="阶段数量">
            {{ stagedParamList.length }}
          </el-descriptions-item>
          <el-descriptions-item label="参数数量">
            {{ paramList.length }}
          </el-descriptions-item>
        </el-descriptions>

        <el-collapse class="program-detail__stages" accordion>
          <el-collapse-item
            v-for="stage in stagedParamList"
            :key="stage.stageOrder"
            :name="stage.stageOrder"
            :title="`第${stage.stageOrder}阶段（${stage.params.length} 个参数）`"
          >
            <el-table :data="stage.params" size="small" border>
              <el-table-column prop="paramCode" label="参数编码" min-width="150" />
              <el-table-column prop="paramName" label="参数名称" min-width="140" />
              <el-table-column prop="paramUnit" label="单位" width="80" />
              <el-table-column label="状态" width="80">
                <template #default="{ row }">
                  <el-tag :type="row.hasAlarm ? 'danger' : 'success'" size="small">
                    {{ row.hasAlarm ? "报警" : "正常" }}
                  </el-tag>
                </template>
              </el-table-column>
            </el-table>
          </el-collapse-item>
        </el-collapse>
      </div>
      <el-empty v-else description="暂无方案信息" :image-size="72" />
    </el-drawer>

    <el-dialog
      :before-close="handleClose"
      style="margin-top: 35vh !important"
      :close-on-click-modal="false"
      title="参考坐标系设置"
      v-model="setAxisVisiable"
      width="600px"
      align-center
      append-to-body
    >
      <el-form label-width="100px">
        <el-form-item
          :rules="[{ required: true, message: '值必填!' }]"
          label="Y轴值范围"
        >
          <el-input
            v-model.trim="axisMin"
            placeholder="最小值"
            maxlength="50"
            style="width: 200px"
          />
          <span>—</span>
          <el-input
            v-model.trim="axisMax"
            placeholder="最大值"
            maxlength="50"
            style="width: 200px"
          />
        </el-form-item>
      </el-form>
      <template #footer class="dialog-footer">
        <el-button type="primary" @click="handleClose">取消</el-button>
        <el-button type="primary" @click="handleConfirm">确认</el-button>
      </template>
    </el-dialog>
  </div>
</template>
<script lang="ts" setup>
// 原项目由自动导入插件提供这些 Vue API，新工程中改为显式导入。
import {
  computed,
  defineAsyncComponent,
  nextTick,
  onMounted,
  ref,
} from "vue";
import { groupBy, orderBy, values, map, isEqual, isNil } from "lodash";
// import { downLoadFileByUrl } from "@/utils";
// import AlarmList from "./components/alarmList.vue";
import {
  queryVcConfigParams,
  batchGetParamDataWithTimeRange,
  queryVcConfigByProcedureCode,
  batchPullParamsDataWithCertainRate,
  getParamDetail,
} from "@/mock/monitor";
import { useRoute } from "vue-router";
import { Operation } from "@element-plus/icons-vue";
import { ElMessage } from "element-plus";
import Decimal from "decimal.js";
import ContextMenu from "@/components/contextMenu.vue";

// 原项目类型文件不存在，使用兼容类型避免脚本报错。
type ParamsTimeData = any;
type RegulationParamsList = any;
type FormDetailData = any;
type ChartMode = "trend" | "raw";

// 原项目 refresh 组合式函数不存在，先留空，避免初始化时报错。
const useRefreshRequest = () => undefined;

// 原项目下载工具不存在，用浏览器原生下载能力兼容原调用。
const downLoadFileByUrl = (url: string, fileName: string) => {
  const link = document.createElement("a");
  link.href = url;
  link.download = fileName;
  link.click();
};

const ParamTrendCompareChart = defineAsyncComponent(
  () => import("@/components/echarts/ParamTrendCompareChart.vue"),
);

// 原项目 store 不存在，使用本地默认值替代原 globalStore。
// const globalStore = useGlobalStore();
// const { refreshTimer, timeOptions } = storeToRefs(globalStore);
const refreshTimer = ref(5000);
const timeOptions = ref<string[]>(["近1小时", "近6小时", "近24小时"]);
const unitId = ref(localStorage.getItem("unitCode") || "");

const route = useRoute();
// 当前路由procedureId
const activeName = ref<string>("first");
const tabContainer = ref();
const selectTime = ref<string>("");

// const programId = computed(() => route.query.id);
const programId = ref();
const proparamList = ref();
const setAxisVisiable = ref(false);
const axisMin = ref();
const axisMax = ref();
const referenceAxisMin = ref<number | null>(null);
const referenceAxisMax = ref<number | null>(null);

// 用 Decimal 精确解析 Y 轴范围，避免浮点误差
const toAxisDecimal = (value: unknown) => {
  if (value === "" || value === null || value === undefined) return null;
  try {
    const decimal = new Decimal(value as Decimal.Value);
    // 保留原有“必须是有限 number”的约束：超出 double 范围的值旧代码会被拒绝，
    // 这里同样拒绝，避免 Decimal 放行后传给图表变成 Infinity 被静默忽略。
    return decimal.isFinite() && Number.isFinite(decimal.toNumber())
      ? decimal
      : null;
  } catch {
    return null;
  }
};

const resetReferenceAxis = () => {
  referenceAxisMin.value = null;
  referenceAxisMax.value = null;
  axisMin.value = "";
  axisMax.value = "";
};

const procedureId = computed(() => {
  return route.query.procedureId as string;
});
const currentProgram = computed(() =>
  proparamList.value?.find((item) => item.id === programId.value),
);
const vcConfigName = computed(() => {
  const routeName = route.query.vcConfigName as string;

  return routeName || currentProgram.value?.vcConfigName || "变工况方案";
});

const paramCodes = computed(() => {
  return comparisonParamCodes.value;
});

const chartRef = ref();
// 原始时序列表
const timeDataList = ref<ParamsTimeData[]>([]);
const chartLoading = ref(false);
const chartMode = ref<ChartMode>("trend");
const handleModeChange = (mode: ChartMode) => {
  chartMode.value = mode;
};

const activeStage = ref("");
const lastActiveStage = ref("");
const paramList = ref<any[]>([]);
const selectedParamCodes = ref<any[]>([]);
const comparisonParamCodes = ref<string[]>([]);
const pendingParamCodes = ref<string[]>([]);
const MAX_LEFT_AXIS_PARAM_COUNT = 5;
const MAX_COMPARE_PARAM_COUNT = 20;
// 参数详情抽屉
const paramDetailShow = ref<boolean>(false);
// 参数详情数据
const paramDetailData = ref<FormDetailData | null | any>();
// 方案详情抽屉
const programDetailShow = ref<boolean>(false);
// 将参数列表按阶段分组
const stagedParamList = computed(() =>
  map(groupBy(paramList.value, "stageOrder"), (items, stageOrder) => {
    return {
      stageOrder: stageOrder,
      params: items,
    };
  }),
);

const comparisonParams = computed(() => {
  const paramMap = new Map(
    paramList.value.map((item) => [item.paramCode, item]),
  );
  const dataMap = new Map(
    timeDataList.value.map((item) => [item.paramCode, item]),
  );
  return comparisonParamCodes.value.map((paramCode) => {
    const param = paramMap.get(paramCode) || {};
    const dataItem = dataMap.get(paramCode);
    const values = (dataItem?.dataList || [])
      .map((point) => Number(point.value))
      .filter(Number.isFinite);
    return {
      ...param,
      paramCode,
      paramName: dataItem?.paramName || param.paramName || "",
      paramUnit: dataItem?.paramUnit ?? param.paramUnit ?? "",
      min: values.length ? Math.min(...values) : null,
      max: values.length ? Math.max(...values) : null,
    };
  });
});

const formatRangeValue = (value: number | null, unit = "") =>
  isNil(value)
    ? "--"
    : `${Number(value).toFixed(2)}${unit ? ` ${unit}` : ""}`;

const websocketEcharts = (newData: ParamsTimeData[]) => {
  const data: ParamsTimeData[] = [...timeDataList.value];
  if (!data.length) return;
  data.forEach((item) => {
    const matched = newData.find((child) => item.paramCode === child.paramCode);
    if (matched) {
      const res = duplicateRemoval(item.dataList, matched.dataList);
      item.dataList = item.dataList.concat(res);
      item.dataList.splice(0, res.length);
    } else {
      return item;
    }
  });
  // 更新图表数据
  timeDataList.value = data as [];
};
//实时数据对比去重
const duplicateRemoval = (oldList: any, newList: any) => {
  const mp = new Map();
  oldList.forEach((item) => {
    mp.set(item.timestamp, item);
  });
  const res: any = [];
  newList.forEach((item) => {
    const timestamp = mp.get(item.timestamp);
    if (!timestamp) {
      res.push(item);
    }
  });
  return res;
};

const showMenu = ref(false);
const currentContextParam = ref<any>(null);
const referenceParamCode = ref<any>(null);
const menuPosition = ref({ x: 0, y: 0 });
const menuItems = [
  {
    label: "设为参考坐标系",
    action: () => {
      console.log("设为参考坐标系");
      handleSetCoordinate();
    },
  },
  {
    label: "查看参数信息",
    action: () => {
      console.log("查看参数信息");
      handleShowParamDetail();
    },
  },
  {
    label: "查看方案配置",
    action: () => {
      console.log("查看方案配置");
      handleShowProgramDetail();
    },
  },
];

const showContextMenu = (e, item, flag) => {
  console.log("showContextMenu", e, item);
  menuPosition.value = {
    x: e.clientX,
    y: e.clientY,
  };
  showMenu.value = true;
  currentContextParam.value = item;
};

const closeContextMenu = () => {
  showMenu.value = false;
};

const handleContextMenuSelect = (item: any) => {
  closeContextMenu();
  item.action?.();
};

const handleSetCoordinate = () => {
  console.log("handleSetCoordinate");
  const nextParamCode = currentContextParam.value.paramCode;
  if (referenceParamCode.value !== nextParamCode) {
    resetReferenceAxis();
  }
  referenceParamCode.value = nextParamCode;
};

const handleShowParamDetail = async () => {
  const res: any = await getParamDetail({
    paramCode: currentContextParam.value!.paramCode,
    systemCode: currentContextParam.value!.value,
    unitId: unitId.value,
  });
  paramDetailData.value = res?.data || null;
  paramDetailShow.value = true;
};

const paramDetailClose = (needReload?: boolean) => {
  paramDetailData.value = null;
  paramDetailShow.value = false;
  // if (needReload) store.getPageList({ pageNum: pageNum.value });
};

const handleShowProgramDetail = async () => {
  programDetailShow.value = true;
};

const programDetailClose = () => {
  programDetailShow.value = false;
};

const handleTimeChange = async () => {
  console.log("handleTimeChange");
  getParamsTimeDataByProcedureId(false);
};

const refreshFn = async () => {
  // 刷新参数列表
  await getParamList();
  // 实时刷新曲线
  const res = await batchPullParamsDataWithCertainRate({
    unitId: unitId.value,
    paramCodesList: paramCodes.value,
    rate: `${refreshTimer.value / 1000}秒`,
  });
  websocketEcharts(res?.data || []);
};

// 实时刷新曲线数据
useRefreshRequest({
  asyncTask: async () => {
    await refreshFn();
  },
});

const addComparisonParamCodes = async (codes: string[]) => {
  const available = Array.from(new Set(codes)).filter(
    (code) => code && !comparisonParamCodes.value.includes(code),
  );
  const remaining =
    MAX_COMPARE_PARAM_COUNT - comparisonParamCodes.value.length;
  if (remaining <= 0) {
    ElMessage.warning("最多只能添加20个对比参数");
    return;
  }
  const accepted = available.slice(0, remaining);
  if (accepted.length < available.length) {
    ElMessage.warning("最多只能添加20个对比参数");
  }
  if (!accepted.length) return;
  comparisonParamCodes.value.push(...accepted);
  accepted.forEach((code) => {
    if (
      selectedParamCodes.value.length < MAX_LEFT_AXIS_PARAM_COUNT &&
      !selectedParamCodes.value.includes(code)
    ) {
      selectedParamCodes.value.push(code);
    }
  });
  await getParamsTimeDataByProcedureId(false);
};

const handleAddComparisonParams = async () => {
  if (!pendingParamCodes.value.length) {
    ElMessage.warning("请先选择要添加对比的参数");
    return;
  }
  await addComparisonParamCodes(pendingParamCodes.value);
  pendingParamCodes.value = [];
};

const toggleComparisonParam = (paramCode: string) => {
  if (selectedParamCodes.value.includes(paramCode)) {
    selectedParamCodes.value = selectedParamCodes.value.filter(
      (code) => code !== paramCode,
    );
    return;
  }
  if (selectedParamCodes.value.length >= MAX_LEFT_AXIS_PARAM_COUNT) {
    ElMessage.warning("最多只能选择5个，请先取消一个已选项后再添加");
    return;
  }
  selectedParamCodes.value.push(paramCode);
};

// 根据所选阶段设置已选paramCodes
const setSelectedParamCodes = () => {
  const stageParamCodes =
    stagedParamList.value
      .find((it) => it.stageOrder === activeStage.value)
      ?.params?.map((ele) => ele.paramCode) || [];
  comparisonParamCodes.value = stageParamCodes;
  selectedParamCodes.value = stageParamCodes.slice(
    0,
    MAX_LEFT_AXIS_PARAM_COUNT,
  );
  pendingParamCodes.value = [];
};

// 收缩栏始终有一个打开
const handleCollapseChange = async (value) => {
  console.log("handleCollapseChange", value, activeStage.value);
  if (value !== "" && value !== undefined && value !== null) {
    lastActiveStage.value = value;
    referenceParamCode.value = null;
    resetReferenceAxis();
    setSelectedParamCodes();
    await getParamsTimeDataByProcedureId(false);
    return;
  }
  await nextTick();
  activeStage.value = lastActiveStage.value;
  // setSelectedParamCodes();
  // await getParamsTimeDataByProcedureId(false);
};

//根据变工况方案id查询参数列表
async function getParamList(isFirst?: boolean) {
  try {
    // if (!route.query?.id) return ElMessage.error("缺少变工况方案Id!");
    const res: any = await queryVcConfigParams({
      // id: route.query.id,
      id: programId.value || "",
    });
    // 首次进页面 或者 参数列表发生变化
    if (isFirst || !isEqual(paramList.value, res.data)) {
      paramList.value = res?.data || [];
      paramList.value.sort((a, b) => a.stageOrder - b.stageOrder);
      const defaultStage = paramList.value?.[0]?.stageOrder || 1;
      activeStage.value = `${defaultStage}`;
      lastActiveStage.value = `${defaultStage}`;
      await nextTick();
      // 默认选中排序第一个阶段的参数
      setSelectedParamCodes();
      // 刷新模式且参数发生变化
      if (!isFirst) {
        await getParamsTimeDataByProcedureId(false);
      }
    }
  } catch (e) {
    console.log(e);
  }
}

// 根据规程ID批量查询参数的时序数据
const getParamsTimeDataByProcedureId = async (isFirst) => {
  if (!comparisonParamCodes.value.length) {
    timeDataList.value = [];
    chartLoading.value = false;
    return;
  }
  try {
    chartLoading.value = true;
    // const res = await batchQueryParamsDataByProcedureId({
    //   procedureId: procedureId.value,
    //   timeRange: selectTime.value || "",
    //   order: "paramUnit",
    // });
    const res = await batchGetParamDataWithTimeRange({
      paramCodesList: comparisonParamCodes.value,
      unitId: unitId.value,
      timeRange: selectTime.value || "",
      order: "paramUnit",
    });

    timeDataList.value = (res?.data || []).map((item) => ({
      ...item,
      ...(item.startIndex !== undefined && item.endIndex !== undefined
        ? {
            markarea: {
              startIndex: item.startIndex,
              endIndex: item.endIndex,
            },
          }
        : {}),
    }));
  } catch (e) {
    console.log(e);
    chartLoading.value = false;
  } finally {
    chartLoading.value = false;
  }
};

const handleCommand = (command, index) => {
  const instance = chartRef.value?.getEchartInstance();
  console.log("handleCommand", command, index, chartRef.value, instance);

  if (command === "setAxis") {
    axisMin.value =
      referenceAxisMin.value === null ? "" : String(referenceAxisMin.value);
    axisMax.value =
      referenceAxisMax.value === null ? "" : String(referenceAxisMax.value);
    setAxisVisiable.value = true;
  }
  if (command === "refresh") {
    handleTimeChange();
  }
  if (command === "saveAsImage") {
    const data = instance.getDataURL({
      type: "png",
      name: "echarts",
      pixelRatio: 2,
      backgroundColor: "#051431",
    });
    downLoadFileByUrl(data, `【${vcConfigName.value}】 方案详情曲线图`);
  }
};

const handleAlarmChange = async (item) => {
  getParamList();
};

const handleSearchProgrameList = async () => {
  try {
    const res = await queryVcConfigByProcedureCode({
      procedureCode: route.query.procedureId || "",
    });
    proparamList.value = res.data;
    if (route.query.queryFrom === "mosaicWall") {
      programId.value = proparamList.value?.[0].id || "";
    } else {
      // 从报警记录来的
      programId.value = Number(route.query.id);
      if (!Number.isFinite(programId.value)) {
        programId.value = proparamList.value?.[0]?.id || "";
      }
    }
    // await getParamList(true);
  } catch (error) {
    console.log("error", error);
  }
};

const handleClose = () => {
  axisMin.value =
    referenceAxisMin.value === null ? "" : String(referenceAxisMin.value);
  axisMax.value =
    referenceAxisMax.value === null ? "" : String(referenceAxisMax.value);
  setAxisVisiable.value = false;
};
const handleConfirm = () => {
  const min = toAxisDecimal(axisMin.value);
  const max = toAxisDecimal(axisMax.value);

  if (!min || !max) {
    ElMessage.error("请输入有效的 Y 轴最小值和最大值");
    return;
  }
  if (min.gte(max)) {
    ElMessage.error("Y 轴最小值必须小于最大值");
    return;
  }

  referenceAxisMin.value = min.toNumber();
  referenceAxisMax.value = max.toNumber();
  axisMin.value = min.toString();
  axisMax.value = max.toString();
  setAxisVisiable.value = false;
};

onMounted(async () => {
  selectTime.value = timeOptions.value?.[0] || "";
  await handleSearchProgrameList();
  await getParamList(true);
  await getParamsTimeDataByProcedureId(true);
});
</script>

<style lang="scss" scoped>
.monitor-wrap {
  width: 100%;
  height: 100%;
  overflow-y: scroll;
  box-sizing: border-box;
  padding: 20px 12px 0;

  :deep(.el-tabs) {
    color: #fff;

    .el-tabs__item {
      color: #fff;
    }
  }

  .monitor-title {
    color: #fff;
    text-align: center;
    font-size: 18px;
  }

  .container-chart {
    position: relative;
    height: 60vh;
    margin-top: 25px;
    padding-right: 10px;

    .chart-select {
      position: absolute;
      bottom: 0;
      right: 10px;
      z-index: 10;
      width: 120px;
    }

    .chart-operate1 {
      position: absolute;
      top: -50px;
      right: 0;
      z-index: 10;
      width: 120px;
    }

    .chart-operate0 {
      position: absolute;
      top: -50px;
      right: 344px;
      z-index: 10;
    }

    .chart-operate2 {
      position: absolute;
      top: -50px;
      right: 121px;
      z-index: 10;
      width: 120px;
    }

    .chart-operate3 {
      position: absolute;
      top: -50px;
      right: 222px;
      z-index: 10;
      width: 120px;
    }

    .line-graph {
      height: 100%;
    }
  }

  .table {
    width: 100%;
    overflow: auto;
    margin-bottom: 10px;

    .param-list-title {
      color: #fff;
      font-size: 13px;
    }

    .compare-toolbar {
      display: flex;
      align-items: center;
      gap: 10px;
      margin: 8px 0 16px;

      .compare-select {
        width: 420px;
      }

      .compare-count {
        margin-left: auto;
        color: #8d9bb3;
        font-size: 12px;
      }
    }

    .compare-title {
      margin-bottom: 10px;
      padding-left: 8px;
      color: #fff;
      font-size: 14px;
      border-left: 4px solid #409eff;
    }

    .dark-collapse-wrap {
      background: transparent;

      :deep(.el-collapse) {
        background: transparent;
        border-top: none;
        border-bottom: none;
      }

      :deep(.el-collapse-item) {
        background: transparent;
      }

      :deep(.el-collapse-item__header) {
        background: transparent;
        color: #fff;
        border-bottom: 1px solid rgb(255 255 255 / 15%);
      }

      :deep(.el-collapse-item__wrap) {
        background: transparent;
        border-bottom: 1px solid rgb(255 255 255 / 15%);
      }

      :deep(.el-collapse-item__content) {
        background: transparent;
        color: #fff;
        padding: 16px;
      }

      :deep(.el-collapse-item__arrow) {
        color: #fff;
      }
    }

    .system-list {
      display: grid;
      grid-template-columns: repeat(auto-fill, minmax(120px, 1fr));
      gap: 15px;
      justify-content: start;
      max-height: 35vh;
      overflow-y: auto;
      padding: 20px 10px 10px;

      .mosaic-box {
        display: flex;
        min-width: 0;
        height: 45px;
        align-items: center;
        justify-content: center;
        padding: 4px 8px;
        box-sizing: border-box;
        font-size: 14px;
        color: #fff;
        cursor: pointer;
        background: #6a6aed;
        border-radius: 5px;
      }

      .mosaic-box-selected {
        border: 1px solid #f2f2f2;
      }

      .mosaic-box-red {
        animation: blinker 1s linear infinite;
      }

      @keyframes blinker {
        0% {
          background-color: var(--alarm-color-red);
        }

        50% {
          background-color: #fff;
        }

        100% {
          background-color: var(--alarm-color-red);
        }
      }

      .mosaic-box-yellow {
        background: var(--alarm-color-orange);
      }

      .system-desc {
        display: flex;
        min-width: 0;
        max-width: 100%;
        flex-direction: column;
        text-align: center;

        .main-desc {
          font-size: 14px;
          max-width: 100%;
          overflow: hidden;
          white-space: nowrap;
          text-overflow: ellipsis;
        }

        .vice-desc {
          font-size: 12px;
          max-width: 300px;
          white-space: nowrap;
          overflow: hidden;
          text-overflow: ellipsis;
        }
      }
    }

    .system-list.compare-list {
      grid-template-columns: repeat(5, minmax(0, 1fr));
      max-height: none;
      padding: 0 10px 16px;

      .mosaic-box {
        height: 44px;
      }

      .mosaic-box-unselected {
        background: #2f8ee5;
      }

      .mosaic-box-selected {
        color: #1f2937;
        background: #d5d9df;
      }

      .compare-range {
        display: flex;
        justify-content: space-between;
        gap: 10px;
        margin-top: 5px;
        color: #b8c2d4;
        font-size: 11px;
        white-space: nowrap;
      }
    }
  }

  .empty {
    width: 100%;
    height: 48vh;
    color: #666;
    background: #001529;
    margin: auto;
    position: relative;

    .empty-container {
      position: absolute;
      left: 50%;
      top: 50%;
      transform: translate(-50%, -50%);
      line-height: 1.5;
      text-align: center;
      font-size: 12px;
      padding: 30px 0;
    }
  }

  .system-list-empty {
    width: 100%;
    height: 32vh;
    color: #666;
  }

  :deep(.el-table__empty-block) {
    min-height: 35vh;
  }
}
</style>
