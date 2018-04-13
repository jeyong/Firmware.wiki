# Modules
## attitude_estimator_q
 * main -> start -> px4_task_spawn_cmd -> task_main_trampoline -> task_main -> px4_poll(_sensors_sub)
## camera_feedback (no timer)
 * main -> cam_feedback::start -> px4_task_spawn_cmd -> task_main_trampoline -> task_main -> px4_poll
## commander
 * commander_main -> main -> task_spawn -> px4_task_spawn_cmd -> run
## ekf
 * ekf2_main -> main -> task_spawn -> px4_task_spawn_cmd -> run -> px4_poll
## fw_att_control
 * fw_att_control_main -> start -> px4_task_spawn_cmd -> task_main_trampoline -> task_main -> px4_poll
## fw_pos_control_l1
 * fw_pos_control_l1_main -> start -> px4_task_spawn_cmd -> task_main_trampoline -> task_main -> px4_poll
## gnd_att_control
 * gnd_att_control_main -> start -> px4_task_spawn_cmd -> task_main_trampoline -> task_main -> px4_poll
## gns_pos_control
 * gnd_pos_control_main -> start -> px4_task_spawn_cmd -> task_main_trampoline -> task_main -> px4_poll 


***

## logger
 * logger_main -> task_spawn -> px4_task_spawn_cmd -> run_trampoline -> run -> 