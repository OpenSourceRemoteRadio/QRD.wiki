# Welcome to the QRD wiki!
# Update in progress
# Overview

QR Decomposition facilitates finding the inverse of a matrix in a computationally efficient way. QRD design for A10 SoC can be used for efficient matrix inversion.

## Functional Description

### Matrix Inversion

Inverse of a Square Matrix A is A^(-1) such that
                              AA^(-1)=I
where I is the Identity Matrix. Many algorithms are proposed for Inverse Matrix computation. Following section describes QR Decomposition for algorithm implementation.

### QR Decomposition

QR matrix decomposition (QRD), sometimes referred to as orthogonal matrix triangularization, is the decomposition of a matrix (A) into an orthogonal matrix (Q) and an upper triangular matrix (R).
                             A = QR
If A is a complex square matrix, then Q is a unitary matrix. QRD can be performed by Gram-Schmidt orthogonalization, Householder transformations or Givens rotations. This module uses Gram-Schmidt orthogonalization as it largely consists of multiplications and additions, which are efficient to implement in FPGAs. QRD is used for matrix inversion. Consider the following simultaneous equations
                             AX = Z
where A, X and Z are matrices. A is of order N × N. X and Z are a column vectors of order N × 1. A and Z are known and X is unknown. The objective is to determine the N different unknowns in the X matrix.
Performing QRD (substituting QR for A) results in:
                             (QR)X = Z
Moving Q to the right hand side of the equation gives:
                             RX = Q^(-1) Z
Q is an orthogonal (unitary) matrix, thus Q-1 is equal to the complex conjugate transpose of Q. This operation requires minimal resources to perform in hardware. So,
                             RX = Z'
where
                             Z^'= Q^(-1) Z
QRD IP supports complex single precision floating point computation. A major application for QRD arises in the DPD adaptation algorithm. The resultant square matrix, obtained by multiplying the generation matrix and its transpose, is inverted as a part of DPD adaptation. QRD IP could be used for this process.

### Back Substitution

For computing Inverse of 16x16 Matrix A, in the equations RX = Z' and Z^'= Q^(-1) Z , consider the known matrix (Z) as

![Back Substitution](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/bs_equation.JPG)

With Z as mentioned above, Z^'= Q^(-1) Z will result in first column of Q^(-1).

![BS Iteration1](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/BS_iteration1.jpg)

With back substitution in RX = Z' , X will result in first column of A^(-1)

![BS Iteration2](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/BS_iteration2.jpg)

To compute 16 columns of A^(-1), 16 iterations needs to be performed with varying known vector Z

![bs_iteration](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/bs_iteration.jpg)

Following is the example to demonstrate, B^(-1), computation with multiple iterations.

![Code Snippet](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/code_snippet.jpg)

### Block Parameter

![Block Parameter](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/block_parameter.jpg)

Refer the following description

![Block Description](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/block_description.jpg)

### Interface Specification

QRD Matrix inversion interface for QRD vectorization of 2 and number of parallel back-substitution instance of 4 is shown below.

![Interface Diagram](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/qrd_interface_diagram.jpg)

![Interface Description](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/interface_description.jpg)

### Interface Timing Diagram

A is the complex square matrix to be inverted with entries A0,0 to A15,15 where first index is the row index and the second index is the column index. size port is driven with the size of the matrix to be inverted. If the Sink_Ready is asserted by matrix inversion IP matrix elements with single precision floating point datatype can be streamed in column major order. Based on the QR decomposition vectorization parameter configured, one or more matrix elements in next rows of same column are concatenated with real component in the least significant 32 bits and imaginary component in the most significant 32 bits.
Refer the below interface timing diagram.

![Sink Interface](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/sink_interface.jpg)

![Sink Interface EOP](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/sink_interface_EOP.jpg)

![Source Interface](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/source_interface.jpg)

![Source Interface EOP](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/source_interface_EOP.jpg)

After all 16 rows are streamed out for 4 columns (BackSubstitution number of instances is 4), Back-Substitution computes next 4 columns of the inverse matrix. Back-Substitution is iterated [size/(BackSubstitution number of instances)] times to compute all columns of inverse matrix.

![Next Column](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/source_interface_nxt_column.jpg)

### Latency

QRD Matrix inversion IP with QRD vectorization of 2 and number of parallel Back-Substitution instances as 4 inverts a 16 x 16 complex matrix in 6000 clock cycles. In a pipelined system qrd matrix inversion IP can accept new matrix to be inverted every 3000 cycles as the output of QR Decomposition are stored in RAM for Back-Substitution iterations and the QR Decomposition can decompose next matrix while Back-Substitution is solving previous matrix. Sink_Ready signal in the Avalon Streaming Sink interface is asserted once the matrix inversion IP is ready to accept new matrix to be inverted.

### Tools and Tool versions used in developing this design

* Quartus, 15.0.b185
* DSP Builder, 15.0

### Resource usage

The resource usage for the various DSPBA design blocks targeted to Arria 10 (Device : 10AS066N3F40E2SGE2), for QRD vectorization value of 2 and number of parallel back-substitution instance 4, is

| Resource | Resource usage |
| --------------------- | --------------------- |
| Logic Utilization (In ALMs) | 5,491 |
| DSP blocks | 54 |
| Block memory bits | 111,616 |
| Total Registers | 11179 |
| RAM blocks | 22 |

### FMAX

| Clock domains | Fmax(MHz) | Target frequency |
| ------------------ | ------------------ | ------------------ |
| QRD(All paths) | 357.53MHz | 400MHz |

### System Integration

QRD Matrix inversion IP can be integrated with Avalon Streaming interface compliant blocks supporting backpressure. Refer the system given below:

![System Integration](https://github.com/OpenSourceRemoteRadio/QRD/blob/master/doc/images/system_integration.jpg)

Input streaming block streams input matrix to be inverted when qrd_matrix_inversion block asserts Sink_Ready to the input streaming block. Computed inverse matrix elements are streamed to output processing block when Source_Ready is asserted by the output processing block. size port should be driven with size of the matrix to be inverted.


