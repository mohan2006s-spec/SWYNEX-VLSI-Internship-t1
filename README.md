
`timescale 1ns/1ps

module logic_spec_tb;

reg reset;
reg enable;
reg input_a;
reg input_b;

wire output_y;

reg expected;
integer i;
integer errors;

logic_spec dut (
    .reset(reset),
    .enable(enable),
    .input_a(input_a),
    .input_b(input_b),
    .output_y(output_y)
);

initial begin

    errors = 0;

    reset = 0;
    enable = 0;
    input_a = 0;
    input_b = 0;

    $display("RESET ENABLE A B | Y | EXPECTED");

    for (i = 0; i < 16; i = i + 1) begin

        reset = (i >> 3) & 1;
        enable = (i >> 2) & 1;
        input_a = (i >> 1) & 1;
        input_b = i & 1;

        expected = (~reset) & enable & input_a & input_b;

        #10;

        if (output_y !== expected) begin
            $display("FAIL: %b %b %b %b | %b | %b",
            reset, enable, input_a, input_b, output_y, expected);
            errors = errors + 1;
        end
        else begin
            $display("PASS: %b %b %b %b | %b | %b",
            reset, enable, input_a, input_b, output_y, expected);
        end

    end

    if (errors == 0)
        $display("ALL 16 TESTS PASSED");
    else
        $display("FAILED TESTS = %d", errors);

    $finish;

end

endmodule
