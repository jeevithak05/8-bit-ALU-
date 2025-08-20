# 8-bit-ALU-
An Arithmetic Logic Unit (ALU) is the core component of a CPU, responsible for performing arithmetic and logic operations.
module alu_8bit (
    input [7:0] A,
    input [7:0] B,
    input [3:0] opcode,
    output reg [7:0] result,
    output reg carry,
    output reg zero
);

    always @(*) begin
        carry = 0; // default
        case (opcode)
            4'b0000: begin // ADD
                {carry, result} = A + B;
            end
            4'b0001: begin // SUB
                {carry, result} = A - B;
            end
            4'b0010: begin // AND
                result = A & B;
            end
            4'b0011: begin // OR
                result = A | B;
            end
            4'b0100: begin // XOR
                result = A ^ B;
            end
            4'b0101: begin // NOT
                result = ~A;
            end
            4'b0110: begin // Shift Left
                result = A << 1;
                carry = A[7]; // MSB shifted out
            end
            4'b0111: begin // Shift Right
                result = A >> 1;
                carry = A[0]; // LSB shifted out
            end
            4'b1000: begin // Increment
                {carry, result} = A + 1;
            end
            4'b1001: begin // Decrement
                {carry, result} = A - 1;
            end
            default: begin
                result = 8'b00000000;
                carry = 0;
            end
        endcase

        // Zero flag
        if (result == 8'b00000000)
            zero = 1;
        else
            zero = 0;
    end

endmodule
