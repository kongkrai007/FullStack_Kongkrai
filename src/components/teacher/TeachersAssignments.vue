<template>
  <div class="h-dvh w-screen bg-gray-100" style="font-family: 'Prompt', sans-serif;">
    <TeacherForm
      :teacher="teacher"
      :criteria="criteria"
      @save-draft="saveDraft"
      @submit="submitEvaluation"
    />
  </div>
</template>

<script>
import TeacherForm from "../../views/teacherForm.vue";
import JsonData from "../../resource/criteria.json";

export default {
  name: "TeachersAssignments",

  components: { TeacherForm },

  data() {
    return {
      teacher: JsonData.teacher,
      criteria: JsonData.criteria
    };
  },

  methods: {
    saveDraft(data) {
      console.log("บันทึก:", data);
    },

    submitEvaluation(data) {
      console.log("ส่งผลประเมิน:", data);
    }
  }
};
</script>
