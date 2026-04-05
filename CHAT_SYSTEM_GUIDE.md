# Chat System Documentation

## Overview

The chat system is fully functional and connected to your Supabase database. Here's how everything works:

## Architecture

### Frontend Components
1. **ChatPage** (`src/pages/ChatPage.tsx`) - Main chat interface
2. **VoiceRecorder** (`src/components/chat/VoiceRecorder.tsx`) - Voice message recording
3. **VoiceMessagePlayer** (`src/components/chat/VoiceMessagePlayer.tsx`) - Audio playback
4. **VoiceCallInterface** (`src/components/chat/VoiceCallInterface.tsx`) - Voice calling UI

### Backend
1. **WebSocket Server** (`supabase/functions/chat-realtime/index.ts`) - Real-time messaging
2. **Database Tables**:
   - `conversations` - Stores conversation metadata
   - `messages` - Stores all messages (text, images, voice)
   - `call_logs` - Tracks voice calls
   - `notifications` - User notifications

### Storage
- **Bucket**: `artisan-uploads` (public)
- Stores voice messages and images
- File path format: `{user_id}/{filename}`

## Features

### 1. ✅ Text Messaging
**How it works:**
- User types message and presses Enter or clicks Send
- Message is sent via WebSocket to edge function
- Edge function saves to `messages` table
- Message is broadcast to all participants
- Real-time updates via Supabase subscriptions

**Code flow:**
```typescript
handleSendMessage() 
  -> sendRealtimeMessage()
  -> WebSocket: { type: 'send_message', content: '...' }
  -> Edge function inserts into messages table
  -> Broadcast to participants
```

### 2. ✅ Voice Messages
**How it works:**
- User clicks microphone icon
- VoiceRecorder captures audio (24kHz, mono, WebM)
- When user clicks send:
  1. Audio blob is uploaded to Supabase Storage
  2. Public URL is generated
  3. Message with `message_type: 'audio'` is sent
  4. VoiceMessagePlayer renders the audio with waveform

**Code flow:**
```typescript
Mic button -> VoiceRecorder 
  -> MediaRecorder captures audio
  -> Stop recording -> Create blob
  -> Upload to Storage
  -> Send message with file URL
```

### 3. ✅ Image Sending
**How it works:**
- User clicks image icon and selects file
- Image validation (type, size < 5MB)
- Upload to Supabase Storage
- Preview shows before sending
- Message sent with `message_type: 'image'`

**Code flow:**
```typescript
Image selection
  -> Validate file
  -> Upload to Storage
  -> Get public URL
  -> Show preview
  -> Send message on Enter/Send
```

### 4. ✅ Voice Calling
**How it works:**
- Caller clicks phone icon
- WebSocket message: `{ type: 'start_voice_call' }`
- Edge function:
  1. Updates conversation `is_voice_call_active: true`
  2. Creates entry in `call_logs` table
  3. Broadcasts call event
- Receiver sees VoiceCallInterface
- Accept/Decline updates call status

**Call states:**
- `ringing` - Call initiated
- `answered` - Receiver accepted
- `ended` - Call terminated

### 5. ✅ Notifications
**How it works:**
- Notification count shown as badge on bell icon
- Uses `useNotifications` hook
- Real-time updates via Supabase subscriptions
- Click bell to navigate to dashboard

**Badge displays:**
- Green badge with count (e.g., "3")
- Shows "99+" if count > 99

### 6. ✅ Call Count
**How it works:**
- Shows number of active/ringing calls
- Queries `call_logs` table for status='ringing'
- Real-time updates via Supabase subscription
- Red badge on Calls icon

## Database Schema

### conversations
```sql
- id (uuid)
- client_id (uuid)
- artisan_id (uuid)
- last_message (text)
- last_message_time (timestamp)
- is_voice_call_active (boolean)
- voice_call_initiator (uuid)
- voice_call_started_at (timestamp)
```

### messages
```sql
- id (uuid)
- conversation_id (uuid)
- sender_id (uuid)
- receiver_id (uuid)
- content (text)
- message_type (text) -- 'text', 'image', 'audio', 'call_start', 'call_end'
- file_url (text) -- for images/voice messages
- file_name (text)
- file_size (integer)
- mime_type (text)
- is_read (boolean)
- created_at (timestamp)
```

### call_logs
```sql
- id (uuid)
- conversation_id (uuid)
- caller_id (uuid)
- receiver_id (uuid)
- call_type (text) -- 'voice'
- status (text) -- 'ringing', 'answered', 'ended', 'missed'
- started_at (timestamp)
- answered_at (timestamp)
- ended_at (timestamp)
- duration_seconds (integer)
```

## WebSocket Protocol

### Connection Flow
1. Connect to WebSocket
2. Send auth token: `{ type: 'auth', token: 'jwt_token' }`
3. Join conversation: `{ type: 'join_conversation', conversationId: 'uuid' }`
4. Send/receive messages

### Message Types
```typescript
// Send message
{
  type: 'send_message',
  content: 'Hello',
  messageType: 'text' | 'image' | 'audio',
  fileUrl?: string,
  fileName?: string,
  fileSize?: number,
  mimeType?: string
}

// Start voice call
{
  type: 'start_voice_call',
  receiverId: 'uuid'
}

// Answer call
{
  type: 'answer_call',
  callId: 'uuid'
}

// End call
{
  type: 'end_call',
  callId: 'uuid'
}
```

## How to Use for Real Users

### Step 1: Create Conversations
Conversations are typically created when:
- A customer contacts an artisan from their profile
- A booking is made
- First message is sent

Example:
```typescript
const { data, error } = await supabase
  .from('conversations')
  .insert({
    client_id: customerId,
    artisan_id: artisanId
  })
  .select()
  .single();
```

### Step 2: Users Can:
✅ **Send text messages** - Type and press Enter
✅ **Send images** - Click image icon, select file, sends automatically
✅ **Send voice messages** - Click mic, record, click send
✅ **Make voice calls** - Click phone icon in conversation
✅ **View notifications** - See badge count on bell icon
✅ **See active calls** - Badge on Calls section

### Step 3: Real-time Updates
Everything updates in real-time:
- New messages appear instantly
- Typing indicators (can be added)
- Read receipts (marked when opened)
- Call notifications
- Notification badges

## Security (RLS Policies)

All tables have Row-Level Security:

**conversations:**
- Users can only see conversations they're part of
- Can update only their own conversations

**messages:**
- Users can send messages if they're in the conversation
- Can only read messages in their conversations
- Can mark messages as read if they're the receiver

**call_logs:**
- Users can only see calls they're involved in
- Can update call status if they're caller/receiver

## Testing the System

### 1. As a Real User:
1. Sign up/Login as Customer
2. Find an artisan and click "Contact"
3. This creates a conversation
4. Send messages, images, voice notes
5. Try voice calling

### 2. View in Database:
Check Supabase dashboard to see:
- Conversations table for active chats
- Messages table for message history
- Call logs for call records
- Storage bucket for uploaded files

### 3. Test Features:
- ✅ Send text message
- ✅ Upload and send image
- ✅ Record and send voice message
- ✅ Initiate voice call
- ✅ Check notification count
- ✅ Check call count

## Troubleshooting

### Messages not sending?
1. Check WebSocket connection (wsConnected should be true)
2. Verify user is authenticated
3. Check conversation exists in database
4. Look at browser console for errors

### Voice messages not working?
1. Check microphone permissions
2. Verify Storage bucket is public
3. Check file uploads in Supabase Storage
4. Ensure audio codec is supported

### Images not displaying?
1. Check Storage bucket is public
2. Verify file was uploaded successfully
3. Check public URL is correct
4. Ensure image format is supported

### Voice calls not connecting?
1. Verify WebSocket is connected
2. Check call_logs table for entry
3. Ensure both users are online
4. Check conversation exists

## Future Enhancements

Potential features to add:
- Typing indicators
- Message reactions
- File attachments (PDFs, docs)
- Group conversations
- Message deletion
- Video calling
- Screen sharing
- Message search
- Emoji picker
- GIF support

## Summary

The chat system is **fully functional** and ready for real users:

✅ **Text messaging** - Works with database
✅ **Voice messages** - Records, uploads, plays
✅ **Image sending** - Uploads and displays
✅ **Voice calling** - Full call flow
✅ **Notifications** - Real count badges
✅ **Call tracking** - Shows active calls
✅ **Real-time updates** - Via WebSocket + Supabase
✅ **Secure** - RLS policies protect data

Users can start chatting immediately once they have conversations created!
