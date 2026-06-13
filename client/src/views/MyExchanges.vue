<template>
  <div>
    <div style="margin-bottom:24px;">
      <h1 style="color:white;margin-bottom:8px;">交换记录</h1>
      <p style="color:rgba(255,255,255,0.8);">查看你完成的所有交换</p>
    </div>

    <div v-if="loading" style="text-align:center;padding:60px;color:white;">
      加载中...
    </div>

    <div v-else-if="exchanges.length === 0" class="empty-state card">
      <h2>暂无交换记录</h2>
      <p style="margin-bottom:20px;">去市场看看，寻找心仪的盲盒吧！</p>
      <router-link to="/">
        <button class="btn btn-primary">浏览盲盒市场</button>
      </router-link>
    </div>

    <div v-else class="grid" style="gap:20px;">
      <div v-for="exc in exchanges" :key="exc.id" class="card">
        <div style="display:flex;justify-content:space-between;align-items:center;margin-bottom:16px;">
          <span class="badge badge-exchanged" style="font-size:12px;">交换成功</span>
          <span style="color:#999;font-size:13px;">{{ formatDate(exc.createdAt) }}</span>
        </div>

        <div style="display:flex;gap:24px;align-items:center;">
          <div style="flex:1;text-align:center;">
            <p style="color:#667eea;font-weight:600;margin-bottom:8px;">我的物品</p>
            <div v-if="exc.myItem" style="display:flex;gap:12px;align-items:center;justify-content:center;">
              <img :src="appendAuth(exc.myItem.image)"
                   style="width:80px;height:80px;object-fit:cover;border-radius:8px;"/>
              <div style="text-align:left;">
                <p style="font-weight:500;">{{ exc.myItem.realName }}</p>
                <p style="color:#999;font-size:12px;">
                  {{ exc.myItem.mysteryTags ? exc.myItem.mysteryTags.join(', ') : '' }}
                </p>
              </div>
            </div>
          </div>

          <div style="font-size:32px;color:#667eea;">
            &lt;&gt;
          </div>

          <div style="flex:1;text-align:center;">
            <p style="color:#f5576c;font-weight:600;margin-bottom:8px;">对方物品</p>
            <div v-if="exc.otherItem" style="display:flex;gap:12px;align-items:center;justify-content:center;">
              <img :src="appendAuth(exc.otherItem.image)"
                   style="width:80px;height:80px;object-fit:cover;border-radius:8px;"/>
              <div style="text-align:left;">
                <p style="font-weight:500;">{{ exc.otherItem.realName }}</p>
                <p style="color:#999;font-size:12px;">
                  {{ exc.otherItem.ownerName }}
                </p>
              </div>
            </div>
          </div>
        </div>

        <div v-if="exc.otherContact"
             style="margin-top:20px;padding:16px;background:#eef2ff;border-radius:8px;">
          <p style="font-weight:500;margin-bottom:8px;">对方联系方式</p>
          <p style="color:#667eea;font-size:18px;font-weight:600;">{{ exc.otherContact }}</p>
          <p style="color:#999;font-size:12px;margin-top:8px;">请主动联系对方完成物品交换</p>
        </div>

        <div style="margin-top:20px;border-top:1px solid #eee;padding-top:20px;">
          <p style="font-weight:600;margin-bottom:16px;color:#333;">📦 快递信息夹</p>

          <div style="display:grid;grid-template-columns:1fr 1fr;gap:16px;">
            <div style="padding:14px;background:#f0f9ff;border-radius:8px;border:1px solid #e0f2fe;">
              <p style="font-weight:600;margin-bottom:12px;color:#0284c7;">我寄出的快递</p>

              <div v-if="editingMyExpress === exc.id">
                <div style="margin-bottom:10px;">
                  <label style="font-size:12px;color:#666;display:block;margin-bottom:4px;">快递公司</label>
                  <input v-model="myExpressForm.company"
                         style="width:100%;padding:8px;border:1px solid #ddd;border-radius:6px;font-size:14px;"
                         placeholder="如：顺丰、圆通、中通"/>
                </div>
                <div style="margin-bottom:10px;">
                  <label style="font-size:12px;color:#666;display:block;margin-bottom:4px;">快递单号</label>
                  <input v-model="myExpressForm.trackingNumber"
                         style="width:100%;padding:8px;border:1px solid #ddd;border-radius:6px;font-size:14px;"
                         placeholder="请输入快递单号"/>
                </div>
                <div style="margin-bottom:12px;">
                  <label style="font-size:12px;color:#666;display:block;margin-bottom:4px;">寄件备注</label>
                  <textarea v-model="myExpressForm.remark"
                            style="width:100%;padding:8px;border:1px solid #ddd;border-radius:6px;font-size:14px;resize:vertical;min-height:60px;"
                            placeholder="填写寄件备注信息"></textarea>
                </div>
                <div style="display:flex;gap:8px;">
                  <button @click="saveMyExpress(exc)" class="btn btn-primary" style="flex:1;font-size:13px;padding:8px;">
                    保存
                  </button>
                  <button @click="cancelEditMyExpress" class="btn" style="flex:1;font-size:13px;padding:8px;">
                    取消
                  </button>
                </div>
              </div>

              <div v-else>
                <div v-if="exc.myExpress && exc.myExpress.company" style="margin-bottom:8px;">
                  <span style="color:#666;font-size:13px;">公司：</span>
                  <span style="font-weight:500;">{{ exc.myExpress.company }}</span>
                </div>
                <div v-if="exc.myExpress && exc.myExpress.trackingNumber" style="margin-bottom:8px;">
                  <span style="color:#666;font-size:13px;">单号：</span>
                  <span style="font-weight:500;font-family:monospace;">{{ exc.myExpress.trackingNumber }}</span>
                </div>
                <div v-if="exc.myExpress && exc.myExpress.remark" style="margin-bottom:8px;">
                  <span style="color:#666;font-size:13px;">备注：</span>
                  <span style="font-size:13px;">{{ exc.myExpress.remark }}</span>
                </div>
                <div v-if="!exc.myExpress || !exc.myExpress.company" style="color:#999;font-size:13px;margin-bottom:8px;">
                  暂未填写快递信息
                </div>
                <div style="margin-top:10px;padding-top:10px;border-top:1px dashed #bae6fd;">
                  <span style="color:#666;font-size:12px;">对方收货状态：</span>
                  <span style="font-size:12px;font-weight:500;color:#0284c7;">
                    {{ getReceiveStatusLabel(exc.myExpress?.receiveStatus) }}
                  </span>
                </div>
                <button @click="startEditMyExpress(exc)" class="btn btn-outline" style="width:100%;font-size:13px;padding:6px;margin-top:10px;">
                  {{ exc.myExpress && exc.myExpress.company ? '修改快递信息' : '填写快递信息' }}
                </button>
              </div>
            </div>

            <div style="padding:14px;background:#fef3c7;border-radius:8px;border:1px solid #fde68a;">
              <p style="font-weight:600;margin-bottom:12px;color:#d97706;">对方寄出的快递</p>

              <div v-if="exc.otherExpress && exc.otherExpress.company" style="margin-bottom:8px;">
                <span style="color:#666;font-size:13px;">公司：</span>
                <span style="font-weight:500;">{{ exc.otherExpress.company }}</span>
              </div>
              <div v-if="exc.otherExpress && exc.otherExpress.trackingNumber" style="margin-bottom:8px;">
                <span style="color:#666;font-size:13px;">单号：</span>
                <span style="font-weight:500;font-family:monospace;">{{ exc.otherExpress.trackingNumber }}</span>
              </div>
              <div v-if="exc.otherExpress && exc.otherExpress.remark" style="margin-bottom:8px;">
                <span style="color:#666;font-size:13px;">备注：</span>
                <span style="font-size:13px;">{{ exc.otherExpress.remark }}</span>
              </div>
              <div v-if="!exc.otherExpress || !exc.otherExpress.company" style="color:#999;font-size:13px;margin-bottom:8px;">
                对方暂未填写快递信息
              </div>

              <div style="margin-top:12px;padding-top:12px;border-top:1px dashed #fcd34d;">
                <p style="font-size:12px;color:#92400e;margin-bottom:8px;">收货状态：</p>
                <div style="display:flex;gap:6px;flex-wrap:wrap;">
                  <button v-for="status in receiveStatusOptions" :key="status.value"
                          @click="updateReceiveStatus(exc, status.value)"
                          :class="['btn', exc.otherExpress && exc.otherExpress.receiveStatus === status.value ? 'btn-primary' : '']"
                          style="flex:1;min-width:60px;font-size:12px;padding:6px 8px;">
                    {{ status.label }}
                  </button>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>

<script setup>
import { ref, reactive, onMounted } from 'vue'
import { getMyExchanges, appendAuth, updateExchangeExpress } from '../api/index.js'
import { userStore } from '../store/user.js'

const exchanges = ref([])
const loading = ref(true)
const editingMyExpress = ref(null)
const myExpressForm = reactive({
  company: '',
  trackingNumber: '',
  remark: ''
})

const receiveStatusOptions = [
  { value: 'pending', label: '待发货' },
  { value: 'shipping', label: '运输中' },
  { value: 'received', label: '已收货' }
]

function formatDate(dateStr) {
  const date = new Date(dateStr)
  const y = date.getFullYear()
  const m = String(date.getMonth() + 1).padStart(2, '0')
  const d = String(date.getDate()).padStart(2, '0')
  const h = String(date.getHours()).padStart(2, '0')
  const min = String(date.getMinutes()).padStart(2, '0')
  return y + '-' + m + '-' + d + ' ' + h + ':' + min
}

function getReceiveStatusLabel(status) {
  const option = receiveStatusOptions.find(o => o.value === status)
  return option ? option.label : '待发货'
}

async function loadExchanges() {
  loading.value = true
  try {
    exchanges.value = await getMyExchanges(userStore.user.id)
  } catch (e) {
    alert('加载失败')
  } finally {
    loading.value = false
  }
}

function startEditMyExpress(exc) {
  editingMyExpress.value = exc.id
  myExpressForm.company = exc.myExpress?.company || ''
  myExpressForm.trackingNumber = exc.myExpress?.trackingNumber || ''
  myExpressForm.remark = exc.myExpress?.remark || ''
}

function cancelEditMyExpress() {
  editingMyExpress.value = null
}

async function saveMyExpress(exc) {
  try {
    const result = await updateExchangeExpress(exc.id, {
      userId: userStore.user.id,
      side: 'my',
      company: myExpressForm.company,
      trackingNumber: myExpressForm.trackingNumber,
      remark: myExpressForm.remark
    })
    const idx = exchanges.value.findIndex(e => e.id === exc.id)
    if (idx !== -1) {
      exchanges.value[idx].myExpress = result.express
    }
    editingMyExpress.value = null
  } catch (e) {
    alert('保存失败')
  }
}

async function updateReceiveStatus(exc, status) {
  try {
    const result = await updateExchangeExpress(exc.id, {
      userId: userStore.user.id,
      side: 'other',
      receiveStatus: status
    })
    const idx = exchanges.value.findIndex(e => e.id === exc.id)
    if (idx !== -1) {
      exchanges.value[idx].otherExpress = result.express
    }
  } catch (e) {
    alert('更新失败')
  }
}

onMounted(loadExchanges)
</script>
