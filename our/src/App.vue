<template>
  <div class="container">
    <h1>📅 Our Class Timetable</h1>

    <!-- Day Selector -->
    <select v-model="selectedDay">
      <option disabled value="">Select a day</option>
      <option v-for="day in days" :key="day">{{ day }}</option>
    </select>

    <div v-if="selectedDay">
      <h2>{{ selectedDay }}</h2>

      <table>
        <tr>
          <th>Time</th>
          <th>Lesson</th>
        </tr>

        <tr v-for="(slot, i) in schedule[selectedDay]" :key="i">
          <td>{{ slot.time }}</td>

          <td>
            <!-- Fixed -->
            <span v-if="slot.fixed">{{ slot.subject }}</span>

            <!-- Dropdown -->
            <select v-else v-model="slot.subject">
              <option v-for="sub in subjects" :key="sub">
                {{ sub }}
              </option>
            </select>
          </td>
        </tr>
      </table>
    </div>
  </div>
</template>

<script>
export default {
  data() {
    return {
      selectedDay: "",

      days: ["Monday", "Tuesday", "Wednesday", "Thursday", "Friday"],

      // 🔥 ALL SUBJECT OPTIONS (based on your schedule)
      subjects: [
        "UI/UX",
        "JavaScript",
        "Mathematics",
        "Graphic Design",
        "Computer Literacy",
        "Version Control",
        "Game Development",
        "Free Time",
        "Physics",
        "Vue Practice",
        "Français"
      ],

      // 🔥 YOUR CLEANED SCHEDULE
      schedule: {
        Monday: [
          { time: "08:00 - 10:00", subject: "UI/UX", fixed: false },
          { time: "10:00 - 10:30", subject: "Break", fixed: true },
          { time: "10:30 - 12:30", subject: "JavaScript", fixed: false },
          { time: "12:30 - 13:50", subject: "Lunch", fixed: true },
          { time: "13:50 - 15:10", subject: "Mathematics", fixed: false },
          { time: "15:10 - 15:30", subject: "Break", fixed: true },
          { time: "15:30 - 16:50", subject: "Graphic Design", fixed: false }
        ],

        Tuesday: [
          { time: "08:00 - 10:00", subject: "JavaScript", fixed: false },
          { time: "10:00 - 10:30", subject: "Break", fixed: true },
          { time: "10:30 - 12:30", subject: "JavaScript", fixed: false },
          { time: "12:30 - 13:50", subject: "Lunch", fixed: true },
          { time: "13:50 - 15:10", subject: "Computer Literacy", fixed: false },
          { time: "15:10 - 15:30", subject: "Break", fixed: true },
          { time: "15:30 - 16:50", subject: "Version Control", fixed: false }
        ],

        Wednesday: [
          { time: "08:00 - 10:00", subject: "Version Control", fixed: false },
          { time: "10:00 - 10:30", subject: "Break", fixed: true },
          { time: "10:30 - 12:30", subject: "Game Development", fixed: false },
          { time: "12:30 - 13:50", subject: "Lunch", fixed: true },
          { time: "13:50 - 15:10", subject: "Free Time", fixed: false },
          { time: "15:10 - 15:30", subject: "Break", fixed: true },
          { time: "15:30 - 16:50", subject: "Mathematics", fixed: false }
        ],

        Thursday: [
          { time: "08:00 - 10:00", subject: "UI/UX", fixed: false },
          { time: "10:00 - 10:30", subject: "Break", fixed: true },
          { time: "10:30 - 12:30", subject: "JavaScript", fixed: false },
          { time: "12:30 - 13:50", subject: "Lunch", fixed: true },
          { time: "13:50 - 15:10", subject: "Physics", fixed: false },
          { time: "15:10 - 15:30", subject: "Break", fixed: true },
          { time: "15:30 - 16:50", subject: "Vue Practice", fixed: false }
        ],

        Friday: [
          { time: "08:00 - 10:00", subject: "Game Development", fixed: false },
          { time: "10:00 - 10:30", subject: "Break", fixed: true },
          { time: "10:30 - 12:30", subject: "Français", fixed: false },
          { time: "12:30 - 13:50", subject: "Lunch", fixed: true },
          { time: "13:50 - 16:50", subject: "Free Time (Go Home)", fixed: true }
        ]
      }
    }
  }
}
</script>

<style>
.container {
  max-width: 800px;
  margin: auto;
  font-family: Arial;
}

select {
  padding: 6px;
  margin: 10px 0;
}

table {
  width: 100%;
  border-collapse: collapse;
  margin-top: 10px;
}

th, td {
  border: 1px solid #ccc;
  padding: 10px;
}

th {
  background: #f4f4f4;
}
</style>