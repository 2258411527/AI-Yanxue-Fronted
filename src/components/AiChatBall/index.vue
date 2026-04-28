<template>
  <div v-if="isStudent">
    <!-- 悬浮球 -->
    <div class="ai-ball" @click="toggleChat">
      <i class="el-icon-chat-dot-round"></i>
    </div>

    <!-- AI 聊天侧边栏 -->
    <transition name="slide">
      <div class="ai-chat-panel" v-if="chatVisible">
        <div class="chat-header">
          <span>🤖 AI 考研助手</span>
          <i class="el-icon-close" @click="chatVisible = false"></i>
        </div>
        <div class="chat-body" ref="chatBody">
          <div v-for="(msg, idx) in messages" :key="idx" class="msg-item" :class="msg.role">
            <div class="msg-content">{{ msg.content }}</div>
          </div>
          <div v-if="loading" class="msg-item ai">
            <div class="msg-content typing">...</div>
          </div>
        </div>
        <div class="chat-footer">
          <el-input
            v-model="inputText"
            placeholder="输入考研相关问题..."
            @keyup.enter.native="sendMessage"
          >
            <el-button slot="append" icon="el-icon-s-promotion" @click="sendMessage" :disabled="loading"></el-button>
          </el-input>
        </div>
      </div>
    </transition>
  </div>
</template>

<script>
import { mapGetters } from 'vuex'
import request from '@/utils/request'

export default {
  name: 'AiChatBall',
  data() {
    return {
      chatVisible: false,
      inputText: '',
      messages: [],
      loading: false
    }
  },
  computed: {
    ...mapGetters(['roles']),
    isStudent() {
      return this.roles.includes('student')
    }
  },
  methods: {
    toggleChat() {
      this.chatVisible = !this.chatVisible
      if (this.chatVisible) {
        this.$nextTick(() => this.scrollToBottom())
      }
    },
    async sendMessage() {
      const msg = this.inputText.trim()
      if (!msg) return
      this.messages.push({ role: 'user', content: msg })
      this.inputText = ''
      this.loading = true
      this.$nextTick(() => this.scrollToBottom())

      try {
        const { data } = await request.post('/api/ai/chat', { message: msg })
        this.messages.push({ role: 'ai', content: data.data })
      } catch (e) {
        this.messages.push({ role: 'ai', content: '抱歉，AI请求失败，请重试。' })
      } finally {
        this.loading = false
        this.$nextTick(() => this.scrollToBottom())
      }
    },
    scrollToBottom() {
      const el = this.$refs.chatBody
      if (el) el.scrollTop = el.scrollHeight
    }
  }
}
</script>

<style scoped>
.ai-ball {
  position: fixed;
  right: 20px;
  bottom: 80px;
  width: 50px;
  height: 50px;
  border-radius: 50%;
  background: #1890ff;
  color: white;
  display: flex;
  align-items: center;
  justify-content: center;
  font-size: 24px;
  cursor: pointer;
  box-shadow: 0 2px 10px rgba(0,0,0,0.2);
  z-index: 2000;
}

.ai-chat-panel {
  position: fixed;
  right: 20px;
  bottom: 140px;
  width: 360px;
  height: 500px;
  border: 1px solid #ebeef5;
  border-radius: 12px;
  background: white;
  display: flex;
  flex-direction: column;
  box-shadow: 0 2px 15px rgba(0,0,0,0.1);
  z-index: 2000;
}

.chat-header {
  padding: 12px 15px;
  border-bottom: 1px solid #eee;
  font-weight: bold;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.chat-body {
  flex: 1;
  overflow-y: auto;
  padding: 10px;
}

.msg-item {
  margin-bottom: 12px;
  display: flex;
}

.msg-item.user {
  justify-content: flex-end;
}

.msg-content {
  max-width: 70%;
  padding: 8px 12px;
  border-radius: 12px;
  font-size: 14px;
  line-height: 1.5;
}

.msg-item.user .msg-content {
  background: #1890ff;
  color: white;
}

.msg-item.ai .msg-content {
  background: #f0f2f5;
  color: #333;
}

.typing::after {
  content: '';
  animation: dots 1.5s steps(3, end) infinite;
}
@keyframes dots {
  0% { content: '.'; }
  33% { content: '..'; }
  66% { content: '...'; }
}

.chat-footer {
  padding: 10px;
  border-top: 1px solid #eee;
}

.slide-enter-active, .slide-leave-active {
  transition: all 0.3s ease;
}
.slide-enter, .slide-leave-to {
  transform: translateX(100%);
  opacity: 0;
}
</style>