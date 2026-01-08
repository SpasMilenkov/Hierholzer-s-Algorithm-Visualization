<template>
  <div class="flex flex-col h-screen w-full bg-[#F0F4F8] text-[#102A43] font-sans overflow-hidden">
    <header class="bg-white border-b border-[#D9E2EC] shadow-sm z-10 shrink-0">
      <div class="w-full px-6 py-4 flex flex-col lg:flex-row items-center justify-between gap-4">
        <div class="flex items-center gap-3">
          <div class="bg-[#EAE2F8] p-2 rounded-lg text-[#653CAD]">
            <svg
              xmlns="http://www.w3.org/2000/svg"
              width="24"
              height="24"
              viewBox="0 0 24 24"
              fill="none"
              stroke="currentColor"
              stroke-width="2.5"
              stroke-linecap="round"
              stroke-linejoin="round"
            >
              <circle cx="18" cy="5" r="3" />
              <circle cx="6" cy="12" r="3" />
              <circle cx="18" cy="19" r="3" />
              <line x1="8.59" y1="13.51" x2="15.42" y2="17.49" />
              <line x1="15.41" y1="6.51" x2="8.59" y2="10.49" />
            </svg>
          </div>
          <div>
            <h1 class="text-xl font-bold text-[#102A43] tracking-tight">Hierholzer's Algorithm</h1>
            <p class="text-xs text-[#627D98] font-medium">Strict Eulerian Validator</p>
          </div>
        </div>

        <div class="flex-1 max-w-2xl w-full flex gap-2 relative">
          <div class="relative flex-1">
            <input
              v-model="adjInput"
              @keyup.enter="parseAndValidate"
              type="text"
              class="w-full pl-4 pr-4 py-2 bg-[#F0F4F8] border border-[#BCCCDC] rounded-md focus:ring-2 focus:ring-[#CFBCF2] focus:border-[#724BB7] focus:bg-white transition-colors text-sm font-mono text-[#243B53] placeholder-[#829AB1]"
              :class="{
                'border-red-300 bg-red-50 focus:ring-red-200 focus:border-red-500': errorMessage,
              }"
              placeholder="Ex: {{2, 3}, {0}, {1}, {4}, {0}}"
            />
          </div>

          <button
            @click="parseAndValidate"
            class="px-4 py-2 bg-[#653CAD] text-white rounded-md hover:bg-[#51279B] transition font-semibold text-sm shadow-sm"
          >
            Generate
          </button>

          <div class="relative">
            <button
              @click="showExamples = !showExamples"
              class="px-4 py-2 bg-white border border-[#BCCCDC] text-[#486581] rounded-md hover:bg-[#F0F4F8] hover:text-[#243B53] transition font-medium text-sm flex items-center gap-2"
            >
              Examples
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="14"
                height="14"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
                :class="{ 'rotate-180': showExamples }"
                class="transition-transform"
              >
                <polyline points="6 9 12 15 18 9"></polyline>
              </svg>
            </button>
            <div
              v-if="showExamples"
              class="absolute top-full right-0 mt-2 w-72 bg-white border border-[#D9E2EC] rounded-lg shadow-xl z-50 overflow-hidden"
            >
              <div class="py-1">
                <button
                  v-for="(ex, index) in examples"
                  :key="index"
                  @click="loadExample(ex.value)"
                  class="w-full text-left px-4 py-2 text-sm text-[#486581] hover:bg-[#F0F4F8] hover:text-[#102A43] border-b border-[#F0F4F8] last:border-0 group"
                >
                  <span
                    class="font-bold block text-xs uppercase tracking-wide text-[#653CAD] group-hover:text-[#51279B]"
                    >{{ ex.name }}</span
                  >
                  <span class="font-mono text-[10px] opacity-75 truncate block">{{
                    ex.value
                  }}</span>
                </button>
              </div>
            </div>
          </div>

          <button
            @click="resetToDefault"
            class="px-4 py-2 bg-white border border-[#BCCCDC] text-[#486581] rounded-md hover:bg-[#F0F4F8] hover:text-[#243B53] transition font-medium text-sm"
          >
            Reset
          </button>
        </div>

        <div class="flex items-center gap-3 border-l border-[#D9E2EC] pl-4" v-if="steps.length > 0">
          <div class="flex bg-[#F0F4F8] rounded-md p-1 gap-1">
            <button
              @click="prevStep"
              :disabled="currentStepIndex === 0"
              class="p-2 rounded hover:bg-white hover:shadow-sm disabled:opacity-30 disabled:hover:bg-transparent disabled:hover:shadow-none transition text-[#486581]"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <polygon points="19 20 9 12 19 4 19 20"></polygon>
                <line x1="5" y1="19" x2="5" y2="5"></line>
              </svg>
            </button>
            <button
              @click="togglePlay"
              class="p-2 rounded hover:bg-white hover:shadow-sm transition"
              :class="isPlaying ? 'text-[#E12D39]' : 'text-[#17B897]'"
            >
              <svg
                v-if="!isPlaying"
                xmlns="http://www.w3.org/2000/svg"
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <polygon points="5 3 19 12 5 21 5 3"></polygon>
              </svg>
              <svg
                v-else
                xmlns="http://www.w3.org/2000/svg"
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <rect x="6" y="4" width="4" height="16"></rect>
                <rect x="14" y="4" width="4" height="16"></rect>
              </svg>
            </button>
            <button
              @click="nextStep"
              :disabled="currentStepIndex === steps.length - 1"
              class="p-2 rounded hover:bg-white hover:shadow-sm disabled:opacity-30 disabled:hover:bg-transparent disabled:hover:shadow-none transition text-[#486581]"
            >
              <svg
                xmlns="http://www.w3.org/2000/svg"
                width="18"
                height="18"
                viewBox="0 0 24 24"
                fill="none"
                stroke="currentColor"
                stroke-width="2"
                stroke-linecap="round"
                stroke-linejoin="round"
              >
                <polygon points="5 4 15 12 5 20 5 4"></polygon>
                <line x1="19" y1="5" x2="19" y2="19"></line>
              </svg>
            </button>
          </div>
          <div class="flex flex-col w-32">
            <div
              class="flex justify-between text-[10px] text-[#627D98] font-semibold uppercase tracking-wider mb-1"
            >
              <span>Speed</span>
              <span>{{ ((2000 - speed) / 170).toFixed(1) }}x</span>
            </div>
            <input
              v-model.number="speed"
              type="range"
              min="300"
              max="2000"
              step="100"
              class="w-full h-1 bg-[#D9E2EC] rounded-lg appearance-none cursor-pointer accent-[#653CAD]"
            />
          </div>
        </div>
      </div>

      <div
        v-if="errorMessage"
        class="bg-[#FFE3E3] text-[#AB091E] text-sm py-3 px-6 text-center border-t border-[#FFBDBD] font-medium flex justify-center items-center gap-2"
      >
        <svg
          xmlns="http://www.w3.org/2000/svg"
          width="16"
          height="16"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="2"
          stroke-linecap="round"
          stroke-linejoin="round"
        >
          <circle cx="12" cy="12" r="10"></circle>
          <line x1="12" y1="8" x2="12" y2="12"></line>
          <line x1="12" y1="16" x2="12.01" y2="16"></line>
        </svg>
        {{ errorMessage }}
      </div>
    </header>

    <main class="flex-1 flex overflow-hidden">
      <div
        class="flex-1 bg-[#F0F4F8] p-6 flex flex-col items-center justify-center relative overflow-hidden"
      >
        <div v-if="steps.length === 0 && !errorMessage" class="text-center text-[#829AB1]">
          <p class="text-lg font-medium">Please input a valid Eulerian Graph</p>
          <p class="text-sm mt-2 opacity-75">In-degree must equal Out-degree for all vertices.</p>
        </div>

        <div
          v-else-if="steps.length > 0"
          class="relative w-full h-full flex flex-col items-center justify-center"
        >
          <div class="bg-white rounded-xl border border-[#D9E2EC] shadow-sm p-4 relative">
            <div
              class="absolute top-4 left-4 flex gap-4 text-xs font-semibold text-[#486581] bg-[#F0F4F8] px-3 py-2 rounded-lg border border-[#D9E2EC] z-10"
            >
              <div class="flex items-center gap-2">
                <div class="w-2.5 h-2.5 rounded-full bg-[#F0B429]"></div>
                Current
              </div>
              <div class="flex items-center gap-2">
                <div class="w-2.5 h-2.5 rounded-full bg-[#EAE2F8] border border-[#653CAD]"></div>
                In Stack
              </div>
              <div class="flex items-center gap-2">
                <div class="w-2.5 h-2.5 rounded-full bg-white border-2 border-[#17B897]"></div>
                In Circuit
              </div>
            </div>

            <svg width="600" height="500" viewBox="0 0 500 450" class="max-w-full max-h-full">
              <g v-for="(neighbors, from) in initialAdj" :key="'edges-' + from">
                <g v-for="(to, idx) in neighbors" :key="'edge-' + from + '-' + to + '-' + idx">
                  <defs>
                    <marker
                      :id="'arrow-' + from + '-' + to + '-' + idx"
                      markerWidth="6"
                      markerHeight="6"
                      refX="16"
                      refY="3"
                      orient="auto"
                      markerUnits="strokeWidth"
                    >
                      <path d="M0,0 L0,6 L9,3 z" :fill="getEdgeColor(from, to)" />
                    </marker>
                  </defs>
                  <line
                    :x1="getEdgeStart(from, to, idx).x"
                    :y1="getEdgeStart(from, to, idx).y"
                    :x2="getEdgeEnd(from, to, idx).x"
                    :y2="getEdgeEnd(from, to, idx).y"
                    stroke="transparent"
                    stroke-width="10"
                  />
                  <line
                    :x1="getEdgeStart(from, to, idx).x"
                    :y1="getEdgeStart(from, to, idx).y"
                    :x2="getEdgeEnd(from, to, idx).x"
                    :y2="getEdgeEnd(from, to, idx).y"
                    :stroke="getEdgeColor(from, to)"
                    :stroke-width="isCurrentEdge(from, to) ? 3 : 1.5"
                    :marker-end="'url(#arrow-' + from + '-' + to + '-' + idx + ')'"
                    :stroke-dasharray="isEdgeRemoved(from, to) ? '4 4' : 'none'"
                    class="transition-all duration-300"
                  />
                </g>
              </g>

              <g
                v-for="(pos, vertex) in positions"
                :key="'vertex-' + vertex"
                class="transition-all duration-300"
              >
                <circle
                  :cx="pos.x"
                  :cy="pos.y"
                  r="22"
                  :fill="getVertexFill(Number(vertex))"
                  :stroke="getVertexStroke(Number(vertex))"
                  stroke-width="3"
                  class="transition-colors duration-300"
                />
                <text
                  :x="pos.x"
                  :y="pos.y"
                  text-anchor="middle"
                  dy=".35em"
                  class="text-sm font-bold font-mono pointer-events-none"
                  :fill="isInCircuit(Number(vertex)) ? '#048271' : '#102A43'"
                >
                  {{ vertex }}
                </text>
              </g>
            </svg>
          </div>

          <div
            class="mt-6 text-sm text-[#829AB1] font-medium bg-white px-4 py-1 rounded-full border border-[#D9E2EC] shadow-sm"
          >
            Step {{ currentStepIndex + 1 }} of {{ steps.length }}
          </div>
        </div>
      </div>

      <div
        v-if="steps.length > 0"
        class="w-96 bg-white border-l border-[#D9E2EC] flex flex-col shadow-[rgba(0,0,0,0.05)_0px_0px_10px]"
      >
        <div class="p-6 border-b border-[#D9E2EC] bg-[#FAFBFC]">
          <h3 class="text-xs font-bold text-[#486581] uppercase tracking-wider mb-3">
            Current Action
          </h3>
          <div
            :class="[
              'p-4 rounded-lg border text-sm leading-relaxed shadow-sm',
              getActionStyles(currentStep.action),
            ]"
          >
            <span class="font-bold block mb-1 capitalize">{{ currentStep.action }}</span>
            {{ currentStep.explanation }}
          </div>
        </div>

        <div class="flex-1 overflow-y-auto p-6 space-y-6">
          <div>
            <h3
              class="text-xs font-bold text-[#486581] uppercase tracking-wider mb-3 flex items-center justify-between"
            >
              Current Path (Stack)
            </h3>
            <div class="flex flex-col-reverse gap-2">
              <div
                v-if="currentStep.currPath.length === 0"
                class="text-sm text-[#9FB3C8] italic p-2"
              >
                Stack is empty
              </div>
              <div
                v-for="(v, idx) in currentStep.currPath"
                :key="'path-' + idx"
                class="flex items-center gap-3"
              >
                <div class="w-6 text-center text-[10px] text-[#9FB3C8] font-mono">{{ idx }}</div>
                <div
                  :class="[
                    'flex-1 px-3 py-2 rounded border font-mono text-sm shadow-sm transition-all',
                    idx === currentStep.currPath.length - 1
                      ? 'bg-[#FFFBEA] border-[#F0B429] text-[#8D2B0B]'
                      : 'bg-white border-[#D9E2EC] text-[#486581]',
                  ]"
                >
                  Vertex {{ v }}
                  <span
                    v-if="idx === currentStep.currPath.length - 1"
                    class="ml-2 text-[10px] font-bold uppercase tracking-wide text-[#DE911D]"
                    >Top</span
                  >
                </div>
              </div>
            </div>
          </div>

          <hr class="border-[#D9E2EC]" />

          <div>
            <h3
              class="text-xs font-bold text-[#486581] uppercase tracking-wider mb-3 flex items-center justify-between"
            >
              Eulerian Circuit
              <span
                class="text-[10px] font-normal normal-case bg-[#F0FCF9] text-[#048271] px-2 py-0.5 rounded-full"
                >Result</span
              >
            </h3>
            <div class="flex flex-wrap gap-2">
              <span
                v-if="currentStep.circuit.length === 0"
                class="text-sm text-[#9FB3C8] italic p-2"
                >Circuit is empty</span
              >
              <div
                v-for="(v, idx) in currentStep.circuit"
                :key="'circuit-' + idx"
                class="w-8 h-8 flex items-center justify-center bg-[#F0FCF9] border border-[#2DCCA7] text-[#016457] rounded font-mono text-sm font-bold shadow-sm"
              >
                {{ v }}
              </div>
            </div>
          </div>

          <hr class="border-[#D9E2EC]" />

          <div>
            <h3 class="text-xs font-bold text-[#486581] uppercase tracking-wider mb-3">
              Remaining Edges
            </h3>
            <div class="grid grid-cols-1 gap-2">
              <div
                v-for="(neighbors, vertex) in currentStep.adj"
                :key="'adj-' + vertex"
                class="flex items-start text-sm"
              >
                <div class="w-8 font-mono font-bold text-[#243B53] pt-1">{{ vertex }}:</div>
                <div class="flex flex-wrap gap-1 flex-1">
                  <span v-if="neighbors.length === 0" class="text-[#BCCCDC] pt-1 italic text-xs"
                    >None</span
                  >
                  <span
                    v-for="(n, idx) in neighbors"
                    :key="'neighbor-' + idx"
                    class="px-2 py-1 bg-[#F0F4F8] border border-[#D9E2EC] text-[#486581] rounded text-xs font-mono"
                  >
                    {{ n }}
                  </span>
                </div>
              </div>
            </div>
          </div>
        </div>
      </div>
    </main>
  </div>
</template>

<script setup lang="ts">
import { ref, computed, watch, onUnmounted } from 'vue'

interface Step {
  currPath: number[]
  circuit: number[]
  adj: number[][]
  currNode: number | null
  nextNode: number | null
  action: string
  explanation: string
}

interface Position {
  x: number
  y: number
}

const adjInput = ref('{{2, 3}, {0}, {1}, {4}, {0}}')
const initialAdj = ref<number[][]>([[2, 3], [0], [1], [4], [0]])
const steps = ref<Step[]>([])
const currentStepIndex = ref(0)
const isPlaying = ref(false)
const speed = ref(1000)
const errorMessage = ref('')
const positions = ref<Record<number, Position>>({})
let playInterval: number | null = null

const showExamples = ref(false)
const examples = [
  { name: 'Classic Bowtie (5 nodes)', value: '{{2, 3}, {0}, {1}, {4}, {0}}' },
  { name: 'Simple Triangle (3 nodes)', value: '{{1}, {2}, {0}}' },
  { name: 'Double Loop (2 nodes)', value: '{{0, 1}, {0}}' },
  { name: 'Envelope (6 nodes)', value: '{{1, 2}, {2, 3}, {0, 3}, {4, 5}, {1}, {0}}' },
]

const loadExample = (val: string) => {
  adjInput.value = val
  showExamples.value = false
  parseAndValidate()
}

const currentStep = computed(() => {
  return steps.value[currentStepIndex.value] || steps.value[0]
})

const parseAndValidate = () => {
  errorMessage.value = ''
  steps.value = []

  try {
    let input = adjInput.value.trim()
    input = input.replace(/^\{+/, '').replace(/\}+$/, '')
    const groups = input.split(/\}\s*,\s*\{/)

    const adj: number[][] = []
    let edgeCount = 0

    // 1. Parse Input
    for (const group of groups) {
      const cleaned = group.replace(/[\{\}]/g, '').trim()
      if (cleaned === '') {
        adj.push([])
      } else {
        const numbers = cleaned.split(',').map((s) => {
          const num = parseInt(s.trim())
          if (isNaN(num)) throw new Error('Invalid number format')
          return num
        })
        adj.push(numbers)
        edgeCount += numbers.length
      }
    }

    if (adj.length === 0) throw new Error('Empty adjacency list')

    // 2. Validate Degrees (In == Out)
    const n = adj.length
    const inDegree = new Array(n).fill(0)
    const outDegree = new Array(n).fill(0)

    for (let u = 0; u < n; u++) {
      outDegree[u] = adj[u].length
      for (const v of adj[u]) {
        if (v >= n || v < 0) throw new Error(`Edge points to non-existent vertex ${v}`)
        inDegree[v]++
      }
    }

    for (let i = 0; i < n; i++) {
      if (inDegree[i] !== outDegree[i]) {
        throw new Error(
          `Invalid Eulerian Graph: Vertex ${i} has In-Degree ${inDegree[i]} but Out-Degree ${outDegree[i]}.`,
        )
      }
    }

    initialAdj.value = adj
    calculatePositions()

    // 3. Generate Steps & Validate Connectivity
    const generatedSteps = generateSteps(adj, edgeCount)
    steps.value = generatedSteps
    currentStepIndex.value = 0
    isPlaying.value = false
  } catch (error: any) {
    errorMessage.value = error.message || 'Invalid input format'
    steps.value = []
  }
}

const resetToDefault = () => {
  adjInput.value = '{{2, 3}, {0}, {1}, {4}, {0}}'
  parseAndValidate()
}

const calculatePositions = () => {
  const n = initialAdj.value.length
  const centerX = 250
  const centerY = 225
  const radius = 160

  positions.value = {}
  for (let i = 0; i < n; i++) {
    const angle = (2 * Math.PI * i) / n - Math.PI / 2
    positions.value[i] = {
      x: centerX + radius * Math.cos(angle),
      y: centerY + radius * Math.sin(angle),
    }
  }
}

const generateSteps = (originalAdj: number[][], totalEdges: number): Step[] => {
  const adj = originalAdj.map((list) => [...list])
  const allSteps: Step[] = []
  const currPath: number[] = []
  const circuit: number[] = []

  // Find a starting node that has edges
  let startNode = 0
  while (startNode < adj.length && adj[startNode].length === 0) {
    startNode++
  }

  // If graph has edges but startNode went out of bounds, that's weird but I guess why not handle it in case?
  if (startNode >= adj.length && totalEdges > 0) {
    throw new Error('Graph contains edges but no valid start node found.')
  }

  // Push start node
  if (totalEdges > 0) currPath.push(startNode)

  // Step 1: Initialize
  allSteps.push({
    currPath: [...currPath],
    circuit: [...circuit],
    adj: adj.map((list) => [...list]),
    currNode: startNode,
    nextNode: null,
    action: 'initialize',
    explanation: `Start algorithm at Vertex ${startNode}. Push to stack.`,
  })

  while (currPath.length > 0) {
    const currNode = currPath[currPath.length - 1]

    if (adj[currNode].length > 0) {
      const nextNode = adj[currNode].pop()!

      allSteps.push({
        currPath: [...currPath],
        circuit: [...circuit],
        adj: adj.map((list) => [...list]),
        currNode,
        nextNode,
        action: 'traverse',
        explanation: `Vertex ${currNode} has neighbors. Traverse edge ${currNode}→${nextNode}.`,
      })

      currPath.push(nextNode)

      allSteps.push({
        currPath: [...currPath],
        circuit: [...circuit],
        adj: adj.map((list) => [...list]),
        currNode: nextNode,
        nextNode: null,
        action: 'push',
        explanation: `Arrived at ${nextNode}. Push to stack and continue exploration.`,
      })
    } else {
      const removed = currPath.pop()!
      circuit.push(removed)

      allSteps.push({
        currPath: [...currPath],
        circuit: [...circuit],
        adj: adj.map((list) => [...list]),
        currNode: removed,
        nextNode: null,
        action: 'backtrack',
        explanation: `Vertex ${removed} has no remaining edges. Pop from stack & add to circuit.`,
      })
    }
  }

  // An Eulerian circuit must visit every edge.
  // Circuit length is (edges + 1) because it includes the start node repeated.
  if (circuit.length !== totalEdges + 1 && totalEdges > 0) {
    throw new Error(
      'Graph is not strongly connected. Some edges were unreachable from the start node.',
    )
  }

  circuit.reverse()
  allSteps.push({
    currPath: [],
    circuit: [...circuit],
    adj: adj.map((list) => [...list]),
    currNode: null,
    nextNode: null,
    action: 'complete',
    explanation: `Stack empty. Reverse the circuit collection to get the Eulerian path.`,
  })

  return allSteps
}

const togglePlay = () => (isPlaying.value = !isPlaying.value)
const nextStep = () => {
  if (currentStepIndex.value < steps.value.length - 1) currentStepIndex.value++
}
const prevStep = () => {
  if (currentStepIndex.value > 0) currentStepIndex.value--
}

// Styling Helpers
const getEdgeColor = (from: number, to: number): string => {
  if (!currentStep.value) return '#BCCCDC'
  const isCurrentEdge = currentStep.value.currNode === from && currentStep.value.nextNode === to
  const isRemoved = !currentStep.value.adj[from].includes(to)
  if (isCurrentEdge) return '#F0B429'
  if (isRemoved) return '#D9E2EC'
  return '#829AB1'
}

const isCurrentEdge = (from: number, to: number): boolean => {
  if (!currentStep.value) return false
  return currentStep.value.currNode === from && currentStep.value.nextNode === to
}

const isEdgeRemoved = (from: number, to: number): boolean => {
  if (!currentStep.value) return false
  return !currentStep.value.adj[from].includes(to)
}

const getVertexFill = (vertex: number): string => {
  if (!currentStep.value) return '#ffffff'
  const isCurrent = currentStep.value.currNode === vertex
  const isInStack = currentStep.value.currPath.includes(vertex)
  if (isCurrent) return '#F0B429'
  if (isInStack) return '#EAE2F8'
  return '#ffffff'
}

const getVertexStroke = (vertex: number): string => {
  if (!currentStep.value) return '#243B53'
  if (currentStep.value.circuit.includes(vertex)) return '#17B897'
  if (currentStep.value.currPath.includes(vertex)) return '#653CAD'
  return '#102A43'
}

const isInCircuit = (vertex: number): boolean => {
  if (!currentStep.value) return false
  return currentStep.value.circuit.includes(vertex)
}

const getActionStyles = (action: string): string => {
  const styles: Record<string, string> = {
    initialize: 'bg-[#EAE2F8] border-[#CFBCF2] text-[#421987]',
    traverse: 'bg-[#F0F4F8] border-[#BCCCDC] text-[#243B53]',
    push: 'bg-[#FFFBEA] border-[#FCE588] text-[#8D2B0B]',
    backtrack: 'bg-[#F0FCF9] border-[#8EEDD1] text-[#016457]',
    complete: 'bg-[#243B53] border-[#102A43] text-white',
  }
  return styles[action] || 'bg-white border-gray-200'
}

const getEdgeStart = (from: number, to: number, idx: number): Position => {
  if (!positions.value[from]) return { x: 0, y: 0 }
  const start = positions.value[from]
  const end = positions.value[to]
  const dx = end.x - start.x
  const dy = end.y - start.y
  const angle = Math.atan2(dy, dx)
  const offsetAngle = angle + Math.PI / 2
  const offset = idx * 12
  return {
    x: start.x + Math.cos(offsetAngle) * offset,
    y: start.y + Math.sin(offsetAngle) * offset,
  }
}

const getEdgeEnd = (from: number, to: number, idx: number): Position => {
  if (!positions.value[to]) return { x: 0, y: 0 }
  const start = positions.value[from]
  const end = positions.value[to]
  const dx = end.x - start.x
  const dy = end.y - start.y
  const angle = Math.atan2(dy, dx)
  const distance = Math.sqrt(dx * dx + dy * dy)

  const shortenedDistance = distance - 9
  const ratio = shortenedDistance / distance

  const offsetAngle = angle + Math.PI / 2
  const offset = idx * 12

  return {
    x: start.x + dx * ratio + Math.cos(offsetAngle) * offset,
    y: start.y + dy * ratio + Math.sin(offsetAngle) * offset
  }
}

watch([isPlaying, currentStepIndex, speed], () => {
  if (playInterval) {
    clearInterval(playInterval)
    playInterval = null
  }
  if (isPlaying.value && currentStepIndex.value < steps.value.length - 1) {
    playInterval = window.setInterval(() => {
      if (currentStepIndex.value < steps.value.length - 1) {
        currentStepIndex.value++
      } else {
        isPlaying.value = false
      }
    }, speed.value)
  }
})

onUnmounted(() => {
  if (playInterval) clearInterval(playInterval)
})

parseAndValidate()
</script>
