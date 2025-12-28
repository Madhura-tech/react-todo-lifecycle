# To-Do List App - Component Lifecycle & State Management

A complete React To-Do List application demonstrating component lifecycle, state management, and localStorage persistence.

## 🎯 Features

### Core Functionality
- ✅ **Add Tasks**: Create new tasks with Enter key or Add button
- ✅ **Edit Tasks**: Inline editing with save/cancel options
- ✅ **Delete Tasks**: Remove tasks with confirmation
- ✅ **Mark Complete/Undo**: Toggle task completion status
- ✅ **Filter Tasks**: View All/Active/Completed tasks
- ✅ **Persist Data**: localStorage integration for data persistence

### UI/UX Features
- 📱 **Responsive Design**: Mobile-first approach with breakpoints
- 🎨 **Clean Layout**: Modern, minimal interface with smooth animations
- 📊 **Task Statistics**: Real-time counters for all task states
- 🚫 **Empty State**: "No Tasks" UI with contextual messages
- ⌨️ **Keyboard Support**: Enter to add, Escape to cancel editing

### React Concepts Demonstrated
- 🔄 **useState**: Managing tasks, filters, and editing state
- 🔄 **useEffect**: Component lifecycle for localStorage operations
- 🎯 **Event Handling**: Keyboard events, form submissions
- 🔄 **Conditional Rendering**: Dynamic UI based on state
- 📊 **Derived State**: Filtered tasks and statistics

## 🚀 Quick Start

1. **Install dependencies**:
```bash
npm install
```

2. **Start development server**:
```bash
npm start
```

3. **Open browser**: http://localhost:3000

## 📱 Responsive Breakpoints

- **Desktop** (768px+): Full layout with side-by-side elements
- **Tablet** (480px-768px): Stacked layout with adjusted spacing
- **Mobile** (<480px): Compact layout optimized for touch

## 🔧 Component Architecture

### State Management
```javascript
const [tasks, setTasks] = useState([]);           // Task list
const [inputValue, setInputValue] = useState(''); // New task input
const [filter, setFilter] = useState('all');     // Current filter
const [editingId, setEditingId] = useState(null); // Editing state
```

### Lifecycle Hooks
```javascript
// Load from localStorage on mount
useEffect(() => {
  const savedTasks = localStorage.getItem('todos');
  if (savedTasks) setTasks(JSON.parse(savedTasks));
}, []);

// Save to localStorage on tasks change
useEffect(() => {
  localStorage.setItem('todos', JSON.stringify(tasks));
}, [tasks]);
```

## 📊 Key Functions

| Function | Purpose |
|----------|---------|
| `addTask()` | Create new task with unique ID |
| `deleteTask(id)` | Remove task by ID |
| `toggleComplete(id)` | Toggle completion status |
| `startEdit(id, text)` | Enter edit mode |
| `saveEdit()` | Save edited task |
| `cancelEdit()` | Cancel editing |

## 🎨 Design Features

- **Gradient Background**: Modern purple gradient
- **Card Layout**: Clean white container with shadows
- **Emoji Icons**: Visual feedback for actions
- **Hover Effects**: Interactive button states
- **Smooth Transitions**: 0.3s transitions for all interactions
- **Color Coding**: Different states for active/completed tasks

## 📱 Mobile Optimizations

- Touch-friendly button sizes (44px minimum)
- Stacked layout for narrow screens
- Optimized font sizes for readability
- Reduced padding for space efficiency
- Simplified navigation on small screens

## 💾 Data Persistence

Tasks are automatically saved to localStorage:
- **Load**: On component mount
- **Save**: Whenever tasks array changes
- **Format**: JSON serialization
- **Key**: 'todos'

Perfect demonstration of React hooks, component lifecycle, and modern UI patterns!