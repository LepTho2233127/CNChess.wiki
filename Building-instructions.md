# Access to the CAD
The following link gives access to the entirety of the CAD. If parts are missing, you can find them there and see their interactions.

https://cad.onshape.com/documents/8f90f8f964b157ce0b954321/w/8204c32c01fbe5c639675d7a/e/3b9fba05e98d8f4e88c22554?renderMode=0&uiState=69e106f54d370aea9694ff9a
# Manufacturing notes
## 3D printing
All 3D printed parts are FDM printed using a standard 0.4mm nozzle, 0.2mm layer height, 3 walls and 15% gyroid infill. We suggest using supports only on critical regions for better printing quality. The following parts must be printed in a specific orientation due to their compliant nature:
* mobile_rod_hold
* rod_slide
* rod_slide_cable
* rod_end_bottom_side
* rod_end_top_side
* bottom_motor_mount
* top_motor_mount
* tool_head
* servo_cover (esthetic purposes)
* base_stick_cover
* cam_block
* cam_block_stick_cover

Those parts must be printed so that the layer line is parallel the the section of the compliant feature. See this example bellow with the tool_head part:
<img width="772" height="641" alt="image" src="https://github.com/user-attachments/assets/5b8c5a28-aff6-45ce-94c9-371b59011e62" />

The internal_mounting_plate for the camera mount is designed with internal M3 nuts that must be inserted mid-print. The user must add a pause to their print in order to add those nuts.

The rocker end is made of 95A TPU.

## Laser cutting
The wooden sheets making the casing of the chess board are 3/16" thick or 4.6mm with the ones we had. All of the exported DXFs are from the visible face of the boards, it is important to keep in mind when placing the plancks in the laser cutter to always have the good side up and create a prettier casing.

The playing region and the side windows are made of 2mm thick acrylic sheets and the actual playing surface is a vinyl sticker.
# What to buy?
| Item | Description                      | Qty            |
|------|----------------------------------|----------------|
| 1    | M3 nut                           |            120 |
| 2    | SH M3 30mm                       |              5 |
| 3    | SH M3 10mm                       |             70 |
| 4    | SH M3  15mm                      |             30 |
| 5    | SH M3 20mm                       |              5 |
| 6    | SH M3 8mm                        |             25 |
| 7    | SH M3 4 mm                       |              5 |
| 8    | FH M3 18 mm                      |              5 |
| 9    | FH M3 25mm                       |              5 |
| 10   | FH M3 8mm                        |              5 |
| 11   | FH M3 14mm                       |             10 |
| 12   | M2 nut                           |              5 |
| 13   | SH M2 10mm                       |             15 |
| 14   | SH M2 8mm                        |              5 |
| 15   | M5 nut                           |              1 |
| 16   | SH M5 15mm                       |              1 |
| 17   | FH M4 20mm                       |             32 |
| 18   | M3 insert kit                    | min 40 inserts |
| 19   | Pulley_bearing (I6O10H3)         |             18 |
| 20   | Ø10mm 492mm long linear rod      |              2 |
| 21   | Ø10mm 563mm long linear rod      |              2 |
| 22   | Øin 10mm Øout19mm linear bearing |              8 |
| 23   | 20T GT2 pulley                   |              2 |
| 24   | GT2 belt                         |             5m |
| 25   | usb webcam                       |              1 |
| 26   | Ø6mm D-shaft 80mm long           |              1 |
| 27   | Ø6mm D-shaft set-screw ring      |              1 |
| 28   | 4' long Ø1" stick                |              1 |
| 29   | Cable chain links                |             84 |
| 30   | Cable chain end links            |              4 |
| 31   |Ø12x3mm magnets                   |             10 |

Item 1 to 17 are nuts and screws for the whole assembly (SH = socket-head, FH = flat-head).

# Core_XY assembly
## Gantry BOM
| Item | Quantity | Name                     |
|------|----------|--------------------------|
| 1    | 2        | mobile_rod_hold          |
| 2    | 1        | rod_slide                |
| 3    | 8        | 10mm_linear_bearing      |
| 4    | 2        | 492mm_rod                |
| 5    | 2        | 563mm_rod                |
| 6    | 8        | pulley_core              |
| 7    | 8        | pulley                   |
| 8    | 1        | rod_end_bottom_side      |
| 9    | 1        | bottom_motor_mount       |
| 10   | 1        | rod_end_top_side         |
| 11   | 2        | nema_17                  |
| 12   | 1        | top_motor_mount          |
| 13   | 1        | Tool_head_assembly       |
| 13.1 | 1        | rack                     |
| 13.2 | 1        | pinion                   |
| 13.3 | 1        | magnet_hold              |
| 13.4 | 1        | tool_head                |
| 13.5 | 1        | servo mg90s              |
| 13.6 | 1        | pre_pinion               |
| 13.7 | 1        | cable_chain_end          |
| 13.8 | 1        | servo_cover              |
| 14   | 1        | cable_mount_bottom_motor |
| 15   | 3        | cable_chain_end          |
| 16   | 1        | rod_slide_cable          |
| 17   | 16       | pulley_bearing           |
| 18   | 1        | x_cable_spacer           |
| 19   | 1        | y_cable_spacer           |
| 20   | 2        | reverse_belt_clip        |
| 21   | 2        | belt_clip                |
| 22   | 2        | GT2_20T_pulley           |
## tool_head
Start by taking the tool_head part and putting in 2 M3 brass heated thread inserts ("M3 inserts" for short) in the yellow circled holes. Also put 6 M3 nuts down the blue circled holes.

<img width="841" height="708" alt="tool_head_1" src="https://github.com/user-attachments/assets/5ed357f3-f31e-4985-b23a-d7ad61b5022b" />

Put in the 9g servo from the front and then the servo_cover from the top. Fasten the cover with 2 10 mm socket-head M3 screws.

<img width="1033" height="710" alt="image" src="https://github.com/user-attachments/assets/a077f173-469f-4d08-ab63-bd1527f23dba" />

Put in 2 M2 nuts from the top and bottom to end in the blue circles (the image is a section view) and 2 10 mm socket_head M2 where the blue arrows point.

<img width="642" height="650" alt="tool_head_2" src="https://github.com/user-attachments/assets/4e07503a-fca3-4edd-83a7-32de947f8ea8" />

Place the 4 linear bearings in the large compliant holes and secure them by screwing in 4 30 mm socket-head M3 srews down the blue circled holes.

<img width="674" height="505" alt="tool_head_3" src="https://github.com/user-attachments/assets/a56d5470-2d45-48b4-a31e-e5fa891f182d" />

Finish the tool_head_assembly for now by screwing in the cable chain mount using 2 10 mm flat-head M3 screws.

<img width="785" height="492" alt="tool_head_4" src="https://github.com/user-attachments/assets/1dac9199-369c-45d1-9166-840ab453f228" />

## rod_slides
Put together the rod_slide_cable and the mobile_rod_hold part by the dove tail joint. Then place 10 M3 nuts down the holes in the next figure.

<img width="1034" height="716" alt="rod_slide_1" src="https://github.com/user-attachments/assets/fcc75352-fc6b-4563-9842-c7002cee87b5" />

Place in 2 linear bearings in the large holes. Also put in 4 15 mm socket-head M3 screws in the blue circled holes.

<img width="1070" height="336" alt="rod_slide_2" src="https://github.com/user-attachments/assets/08df6eb8-f0a2-4a32-82cc-79a9e5d0dc1e" />

Repeat the steps up to now on the second rod slide.
Place 2 cable chain ends and their spacers on the rod_slide and fasten them with 2 more M3 nuts, 2 25 mm flat-head M3, 2 18 mm flat-head M3 and 2 15 mm socket-head M3 screws.

<img width="576" height="382" alt="image" src="https://github.com/user-attachments/assets/ef8cf0fc-b503-4525-9645-2f746a7cbd0a" />
 
## rod_ends
Put M3 inserts in the yellow circled holes and M3 nuts in the blue ones.

<img width="417" height="306" alt="rod_end_1" src="https://github.com/user-attachments/assets/9077f988-71b0-44e3-b867-b9803cba372d" /> <img width="415" height="288" alt="rod_end_2" src="https://github.com/user-attachments/assets/e48b2e4b-da8d-46be-9ffe-b6e886a93264" />

## motor mounts
Put M3 inserts in the yellow circled holes and M3 nuts in the blue ones.

<img width="413" height="382" alt="motor_mount_!" src="https://github.com/user-attachments/assets/4bc2f598-0a98-483d-817b-cc3568824488" /> 
<img width="484" height="358" alt="motor_mount_2" src="https://github.com/user-attachments/assets/9616c8b8-d549-4bd0-ba88-1efa8a4d116d" />

Screw in both NEMA 17 stepper motors using 8 10 mm socket-head M3 screws.

<img width="476" height="450" alt="image" src="https://github.com/user-attachments/assets/96afab66-8c7d-4f88-877e-8e4fa64f6617" />
<img width="450" height="400" alt="image" src="https://github.com/user-attachments/assets/3bd4ff1e-05a1-4850-b9f7-3ce8b55b14b8" />

Prepare the cable chain end holder, but don't install it yet. Put in an insert in the bottom hole and fasten the cable_chain_end the same way the others are installed using 2 8 mm flat-head M3 screws and nuts.

<img width="440" height="515" alt="cable_chain_support" src="https://github.com/user-attachments/assets/ccfe64ae-8511-4a7b-8854-422265092c67" />

## pull together

Grab the 4 Ø10 mm linear rods and insert the two 492 mm long ones in the tool_head.

Place the two rod_slides at the ends of those rods and lock them in place using the locking screws at the bottom.

<img width="1078" height="345" alt="image" src="https://github.com/user-attachments/assets/6e4d6838-1e05-43ee-b669-92c675844385" />

Insert the 563 mm rods in the rod_slides, place the rod_ends and motor_mounts at the extremeties. Fasten them using 4 15 mm socket-head M3 screws in the circled areas.

<img width="724" height="768" alt="core_1" src="https://github.com/user-attachments/assets/fc767057-2bd1-415e-9ce4-90a4199a347e" />

Place the cable chain holder on the motor mount and fasten it with a 10 mm socket-head M3 screw.

<img width="518" height="615" alt="motor_mount_3" src="https://github.com/user-attachments/assets/96760a83-c553-4e0b-b5d9-df0b6b12c45b" />
 
## belts and pulleys

Each idler pulley is made with:
* pulley
* pulley_core
* 2x pulley_bearing
* M3 washer
* 14 mm flat-head M3
* M3 nut (suposed to be already there)

<img width="465" height="631" alt="image" src="https://github.com/user-attachments/assets/0501e2a1-a7d6-4d77-bb24-d5705957c388" />

Place idler pulleys on top of the core_xy assembly in the blue regions and under in the yellow ones.

<img width="693" height="768" alt="core_2" src="https://github.com/user-attachments/assets/770a53e7-be4e-43a7-a4c8-240c4ff36c76" />

Place 20T Gt2 pulleys on each motors at the same height of the other pulleys.

Place the top belt following the path in the next picture and clip the ends using the appropriate belt clips parts.

<img width="708" height="775" alt="top_belt" src="https://github.com/user-attachments/assets/3c113976-196a-46bd-a32f-f41793f57314" />

<img width="1000" height="750" alt="belt_3" src="https://github.com/user-attachments/assets/d42bb0b1-5c69-4bd8-b103-311c1916dc50" />

You can also place an M3 nut at each belt end and screw in a socket-head M3 from the side to ajust tension. Leave it pretty loose for now to ease the installation in the casing. Those screws must be as short as possible to avoid the idler pulleys so their size depends on the belt length.

Repeat the past steps for the bottom belt following this belt path.

<img width="708" height="775" alt="bottom_belt" src="https://github.com/user-attachments/assets/72d594bf-3b99-4515-8131-4f319cf8f38f" />

Prepare 2 cable chains of each 44 and 40 links and place them according to this picture.

<img width="1000" height="750" alt="global" src="https://github.com/user-attachments/assets/a6bea980-9f98-4353-87c7-e2b98cd67d94" />

# Camera mount assembly
## Camera mount BOM
| Item | Quantity | Name                    |
|------|----------|-------------------------|
| 1    | 1        | 1in_stick               |
| 2    | 1        | base                    |
| 3    | 1        | base_stick_cover        |
| 4    | 1        | internal_mounting_plate |
| 5    | 1        | cam_block               |
| 6    | 1        | cam_block_stick_cover   |
| 7    | 1        | cam_pivot               |
| 8    | 1        | magnificent_webcam      |

## base
Put 6 M3 nuts at the back of the base part. Ligntly screw in the base_stick_caver part using 6 15 mm socket-head screws (yellow circles).
Take the slide_wall part from the casing and add the base and internal mounting plate parts to it by fastening them with 4 20 mm socket-head M3 screws (blue circles).

<img width="1036" height="524" alt="cam_1" src="https://github.com/user-attachments/assets/84120866-19df-4191-b277-026b400597f1" />
 
At this point you may want to start the Casing assembly and come back after.

## camera mount

Fasten the cam_block and cam_block_stick_cover parts together using 4 15 mm socket-head M3 screws and nuts in the blue circled holes. You can also place an M5 nut in the yellow one.

<img width="842" height="633" alt="cam_2" src="https://github.com/user-attachments/assets/bc8938d9-7956-46ce-8387-dac2f82c3dec" />

Our camera is an old Logitech webcam that we drilled to mount. We suggest you to modify the cam_pivot part to better fit your camera (or use some tape).
Mount the cam_pivot part using a 15 mm socket-head M5.

<img width="916" height="608" alt="image" src="https://github.com/user-attachments/assets/1c4f29f1-a0e9-46f6-aee7-784ee6ca2fc7" />

You are now ready to assemble the camera mount in its entirety by fastening the base and the camera mount to a 1 inch diameter stick. The length of this part depends on your camera needs. Ours is about 36"

<img width="423" height="467" alt="image" src="https://github.com/user-attachments/assets/883f07fe-8ff5-44f5-9763-2d09b3904a19" />


# Casing assembly
## Casing BOM
| Item | Quantity | Name                |
|------|----------|---------------------|
| 1    | 1        | motor_side_floor    |
| 2    | 1        | support_side_floor  |
| 3    | 1        | window_side_1       |
| 4    | 1        | window_side_2       |
| 5    | 1        | slide_wall          |
| 6    | 1        | top_support_1       |
| 7    | 1        | top_support_3       |
| 8    | 1        | top_support_2       |
| 9    | 1        | top_1               |
| 10   | 1        | top_2               |
| 11   | 1        | slide               |
| 12   | 1        | rocker_support      |
| 13   | 1        | rocker              |
| 14   | 1        | rocker_end          |
| 15   | 1        | door                |
| 16   | 2        | door_magnet_holder  |
| 17   | 2        | floor_magnet_holder |
| 18   | 14       | top_support_4       |
| 19   | 1        | final_acrylic_shape |
| 20   | 4        | acrylic window      |
| 21   | 6        | straight_wall_mount |
| 22   | 2        | corner_wall_mount   |
| 23   | 2        | floor_plate         |
| 24   | 1        | top_top_1           |
| 25   | 1        | top_top_2           |
| 26   | 1        | top_top_3           |
| 27   | 1        | colomn              |

## top
This section will require a lot of gluing and clamping, be aware.
Start with all the top_support parts and glue them in that manner.

<img width="712" height="406" alt="image" src="https://github.com/user-attachments/assets/325a1d4b-b63b-4f58-ac5b-6a1204c289a9" />

Wait until those parts properly solid and then glue the top_1 and 2 parts on above by applying glue on the outside of the top_supports to avoid making a mess on the acrylic resting spot.

<img width="1242" height="595" alt="image" src="https://github.com/user-attachments/assets/c9c77cd8-1aeb-4f23-9a71-97d1d05afa71" />

Prepare these parts by placing M3 inserts in the appropriate holes:
* slide
* rocker_support
* floor_magnet_holder
* door_magnet_holder
* colomn

## floor
Fasten the floor_plate parts, colomn and floor_magnet_holders using 15 8 mm socket-head M3 scres and 8 M3 nuts.

<img width="732" height="531" alt="image" src="https://github.com/user-attachments/assets/11a21d2d-68ba-4861-b48a-e9b7f75495bd" />

## walls
Use 2 straight_wall_mount, 1 corner_wall_mount, 2 acrylic_windows, 10 10 mm socket-head M3 screws and nuts per wall to make them like the following figure.

<img width="1036" height="363" alt="image" src="https://github.com/user-attachments/assets/196a7a40-935a-4ca9-bd8c-283c65110704" />

Fasten the door_magnet_holders to the door using 4 8 mm socket-head M3 screws.

<img width="1087" height="378" alt="image" src="https://github.com/user-attachments/assets/7b99b2c4-e5f8-4c21-876f-2a175ca9e3cd" />

## slide
Put in 2 pulley bearings in the rocker part.

<img width="559" height="579" alt="image" src="https://github.com/user-attachments/assets/13a119ef-4351-4fb9-b58f-57261ebfe6ed" />

Insert a 80 mm long Ø6 mm D-shaft in the rocker_support part and place in the rocker and locking ring on the D-shaft.

<img width="757" height="507" alt="image" src="https://github.com/user-attachments/assets/8b4d1826-7004-43b3-9232-f6e26db552b4" />

Also fasten 2 straight_wall_mount parts to the slide wall and make sure that the base of the camera mount is installed.

## pull together
Fasten the walls to the floor and bolt the slide walls corners using 10 mm socket-head M3 screws and nuts.

<img width="1042" height="497" alt="image" src="https://github.com/user-attachments/assets/dfc1aa8f-3345-4ec3-b2d9-0c387d59dfa9" />

# Global assembly
## Global BOM
| Item | Quantity | Name                  |
|------|----------|-----------------------|
| 1    | 1        | assembly casing       |
| 2    | 1        | assembly_core_xy      |
| 3    | 1        | electric_box_assembly |
| 4    | 1        | camera mount assembly |
| 5    | 1        | button                |
| 6    | 1        | button_contact        |
| 7    | 1        | button_washer         |
| 8    | 1        | button_nut            |

Screw the core_xy assembly in the bottom of the casing assembly by the 10 last holes in the floor using 10 mm socket-head M3 screws

<img width="1182" height="691" alt="image" src="https://github.com/user-attachments/assets/8fa0965c-ccb9-4d51-85d9-3a279c3af9e1" />

Tension the belts to eliminate any loose or skipping pissibility while not adding too much friction.

Install the electronic box assembly and the 2 limit switches. The x limit is static whether as the y one moves. They are fastened using M2 socket-head screws and nuts.

Power on the servo motor and make sure that it is in the retracted position.
Install the pre_pinion, rack, magnet_hold, 2 3xØ12mm mgnets and pinion using a 4 mm socket-head M3 screw and 2 8 mm socket-head M2 screws.
Put a bit of felt on the top of the magnet to have smooth movement.

<img width="476" height="347" alt="image" src="https://github.com/user-attachments/assets/5be59c4a-d580-49c0-afe6-6626231dae2c" />

Install the rocker and slide. The rocker support must be precisely shimmed to be at the same height as the acrylic.

<img width="758" height="439" alt="image" src="https://github.com/user-attachments/assets/cffa81cf-7f32-454c-a958-57a57065562a" />

You can now place the top. The top is fastened using 8 10 mm socket-head M3 screws and nuts in the wall_mounts. and screw in the play button.

<img width="802" height="488" alt="image" src="https://github.com/user-attachments/assets/c5376cbd-967a-48b5-91ea-a333d8dd54a2" />

Put the door, acrylic playing region and top_top parts to finish the assembly!

<img width="1163" height="614" alt="image" src="https://github.com/user-attachments/assets/d865be9a-bd37-4fbf-8176-662c2136c812" />

# Chess pieces assembly
Each chess piece is made to have a flat-head M4 of maximum 20 mm long and a piece of felt at the bottom. For more stable parts, you can add an M4 insert, but it works well without.

The original files for the chess pieces are from this website:

https://grabcad.com/library/3d-print-chess-set-1

<img width="637" height="412" alt="image" src="https://github.com/user-attachments/assets/97f05977-23a1-47da-a964-f60bb78a7afc" />

