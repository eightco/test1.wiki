
## 1. 딥러닝 학습 라이브러리

### CNTK C++ 
- 다른 c++ API 딥러닝 학습 프레임워크 보다는 편리하게 되어있음(2019년 현재시점) python cntk는 c++ cntk의 thin wrapper
- 확실한 레퍼런스 있음(oo킷)
- 비교적 작은 사용자 커뮤니티
- 새로운 딥러닝 모델이 나왔을때 신속한 기능추가에 시간이 걸릴수도있음
  - group convolution 기능이 탑재될때까지 꽤 오랜 시간이 걸렸었음
- **(중요!)** 현재 onnx포멧 export 에 문제가 있음, 이 문제를 해결 하지 않고서는 tensorRT 또는 intel Inference engine을 현재 사용못함

### Tensorflow python
- 압도적인 커뮤니티, 풍부한 레퍼런스 코드
- 파이썬으로 빠른구현 가능
- 트러블슈팅에 유리
- cntk보다 약간 딸리는 속도
- 파이썬 코드가 공개됨
- 파이썬의 성능 이슈 존재 (대부분의 pc또는 서버급에서는 문제안되나 환경에따라서 문제가될가능성 있음)

### Tensorflow C++ 
- cntk보다 약간 딸리는 퍼포먼스
- C++ 레퍼런스가 적다. 체감상 CNTK c++보다 적다
- CNTK C++에 비해 API가 비교적 덜 추상화되어있어서 개발공수 우려(tensorflow는 많은부분이 python 구현체)
- c++ api 사용 유저층이 적어서 개발시 여러 트러블슈팅이 어느정도 필요할것으로 예상


#### (기타선택지 caffe, pytorch c++, cudnn)


## 2. Inference engine

### TensorRT
- Caffe, Onnx, Uff 포멧 모델 지원
- 모델 최적화 모듈 내장
- 엔비디아 칩에서 최적화 (inference 최적화)
- precision 선택가능(fp16, int8등)
- onnx포멧도 사용이 가능하나 버전 문제나 기능제한때문에 제약이 있음

### TensorFlow C++
- inference할때 내부적으로 TenosorRT사용 가능

### opencv-dnn
- tensorflow, caffe, Torch, Darknet등의 모델 load 가능
- 다양한 디바이스에 유연하게 적용가능(cpu, opencl(gpu), movidius, intel fpga))
- backend 선택가능 (intel inference engine, opencl, halide)
- 인털 cpu에서 최적화가 잘 되어있음
- low precision은 Opencl에서 fp16 지원
- 아무래도 엔비디아칩에서 최적화는 TensorRT보다 딸릴것으로 예상됨

### Intel Inference Engine
- precision 선택가능(fp16 등)
- 모델 최적화 및 변환 모듈이 별도 파이썬 프로그램으로 제공됨
- cpu, gpu, intel fpga에서 구동가능함
- gpu inference는 cldnn기반 구현으로 intel gpu칩에서 최적화된것으로 보여짐
- tensorRT와 마찬가지로 onnx포멧도 사용이 가능하나 버전 문제나 기능제한때문에 제약이 있음

### cntk c++
- 확실하고 검증된 레퍼런스가 존재(oo킷) 
- gpu는 엔비디아 것만 사용가능(cuda)
- 전문적인 inference 전용 라이브러리에 비교하면 아무래도 속도 최적화에 한계가 있을것

