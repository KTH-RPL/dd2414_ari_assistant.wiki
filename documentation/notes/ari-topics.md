# Ari TOPICS

- 1 [Hardware](#hardware)
- 2 [Robot Management](#robot-management)
-   2.1 [Navigation](#navigation)
-   2.2 [Social](#social)
-   2.3 [Speech and Language](#speech-and-language)
- 3 [ACTIONS](#actions)
-   3.1 [Motions](#motions)

* * *

**PAL Documentation**

[https://docs.pal-robotics.com/ari/sdk/23.1.15/topics.html](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics.html)

* * *

# Hardware

- 5 microphones: `/audio/channel0` or `/audio/channel1` … [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/audio-channel0.html#topic-audio-channel0)
- `/audio/sound_direction` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/audio-sound_direction.html#topic-audio-sound-direction) and /audio/sound\_localization [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/audio-sound_localization.html#topic-audio-sound-localization)
- `/audio/speech`: raw audio of speech: published when person finished speaking! [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/audio-speech.html#topic-audio-speech)
- `/audio/voice_detected`: boolean is someone talking now? [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/audio-voice_detected.html#topic-audio-voice-detected)
- `/scan`: LIDAR [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/scan.html#topic-scan)
- `/mobile_base_controller/cmd_vel`: linear and angular vel in m/s [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/mobile_base_controller-cmd_vel.html#topic-mobile-base-controller-cmd-vel)
- Different cameras:
-   `/head_front_camera`
  
  -   `/color/camera_info`: calibration
  
  -   `/color/image_raw/*` : RGB format
-   `/torso_back_camera`
-   `/torso_front_camera`
  
  -   `/aligned_depth_to_color/image_raw/*`
  
  -   `/color/image_raw/*` : RGB format
  
  -   `/depth/color/points`: XYZRGB point cloud

# Robot Management

- `/power_status`
- `/power/battery_level`
- `/power/is_charging`
- `/power/is_plugged`

## Navigation

- `/move_base/current_goal`
- `/map`
- `/mobile_base_controller/odom`
- `/move_base/current_goal`

## Social

- Face detection:
- `/hri_face_detect/ready`: True when node ready [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/hri_face_detect-ready.html#topic-hri-face-detect-ready)
- `/humans/bodies/*/cropped`: cropped image of body detected [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-bodies-cropped.html#topic-humans-bodies-cropped)
- `/humans/bodies/*/joint_states`: joint skeleton [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-bodies-joint_states.html#topic-humans-bodies-joint-states)
- `/humans/bodies/*/position` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-bodies-position.html#topic-humans-bodies-position)
- `/humans/bodies/*/velocity` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-bodies-velocity.html#topic-humans-bodies-velocity)
- `/humans/bodies/tracked`: List of bodies seen by robot [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-bodies-tracked.html#topic-humans-bodies-tracked)
- `/humans/persons/*/body_id` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-persons-body_id.html#topic-humans-persons-body-id)
- `/humans/candidate_matches`: Potential matches between detected faces, bodies, voices and persons [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-candidate_matches.html#topic-humans-candidate-matches)
- `/humans/faces/*/cropped`: cropped face [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-faces-cropped.html#topic-humans-faces-cropped)
- `/humans/faces/*/roi` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-faces-roi.html#topic-humans-faces-roi)
- `/humans/faces/tracked`: List of faces seen by robot [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-faces-tracked.html#topic-humans-faces-tracked)
- `/humans/persons/*/face_id` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-persons-face_id.html#topic-humans-persons-face-id)
- `/humans/persons/*/voice_id` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-persons-voice_id.html#topic-humans-persons-voice-id)
- `/humans/persons/known`: Lists of persons known by robot [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-persons-known.html#topic-humans-persons-known)
- `/humans/persons/tracked`: Lists of persons currently seen by robot [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-persons-tracked.html#topic-humans-persons-tracked)

## Speech and Language

- `/active_listening`: Whether or not recognized speech should be processed [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/active_listening.html#topic-active-listening)
- `/humans/voices/*/audio`: audio stream of voice [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-voices-audio.html#topic-humans-voices-audio)
- `/humans/voices/*/speech`: recognized text [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-voices-speech.html#topic-humans-voices-speech)
- `/humans/voices/tracked`: List of voices currently detected [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/topics/humans-voices-tracked.html#topic-humans-voices-tracked)

# ACTIONS

## Motions

- `/arm_left_controller/follow_joint_trajectory` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/arm_left_controller-follow_joint_trajectory.html#action-arm-left-controller-follow-joint-trajectory)
- `/arm_right_controller/follow_joint_trajectory` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/arm_right_controller-follow_joint_trajectory.html#action-arm-right-controller-follow-joint-trajectory)
- `/head_controller/follow_joint_trajectory` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/head_controller-follow_joint_trajectory.html#action-head-controller-follow-joint-trajectory)
- `/motion_manager` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/motion_manager.html#action-motion-manager)
- `/pickup` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/pickup.html#action-pickup)
- `/place` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/place.html#action-place)
- `/play_motion` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/play_motion.html#action-play-motion)
- `/play_motion_builder_node/build` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/play_motion_builder_node-build.html#action-play-motion-builder-node-build)
- `/play_motion_builder_node/run` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/play_motion_builder_node-run.html#action-play-motion-builder-node-run)
- `/safe_arm_left_controller/follow_joint_trajectory` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/safe_arm_left_controller-follow_joint_trajectory.html#action-safe-arm-left-controller-follow-joint-trajectory)
- `/safe_arm_right_controller/follow_joint_trajectory` [(documentation)](https://docs.pal-robotics.com/ari/sdk/23.1.15/actions/safe_arm_right_controller-follow_joint_trajectory.html#action-safe-arm-right-controller-follow-joint-trajectory)