Track the state of the missing functions in order to run the basic compute example from: https://hello-webgpu-compute.glitch.me/

GPU:
- [x] requestAdapter

Adapter:
- [x] requestDevice

Device:
- [x] createBufferMapped
- [x] createBuffer
- [x] createBindGroupLayout
- [x] createPipelineLayout
- [x] createBindGroup
- [ ] createComputePipeline
- [ ] createShaderModule
- [ ] createCommandEncoder*
- [ ] defaultQueue*

Queue:
- [ ] submit*

CommandEncoder:
- [ ] beginComputePass*
- [ ] copyBufferToBuffer*
- [ ] finish*

ComputePassencoder:
- [ ] setPipeline
- [ ] setBindGroup*
- [ ] dispatch*
- [ ] endPass*

Buffer:
- [ ] mapReadAsync

`*` WIP
