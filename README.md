clc;
clear;

% ================= SERIAL CONFIGURATION =================
port = "COM3";          % CHANGE to your ESP32 port
baud = 115200;          % Serial baud rate
s = serialport(port, baud);
configureTerminator(s, "LF");
flush(s);

% ================= SAMPLING PARAMETERS =================
sampling_frequency = 16000;    % Sampling frequency / rate (Hz)
Fs = sampling_frequency;
Ts = 1/Fs;

number_of_samples = 400;      % <<< FIXED NUMBER OF SAMPLES
T_total = number_of_samples / Fs;   % Capture time (seconds)

% Time vector
t = (0:number_of_samples-1) * Ts;

% Preallocate signal array
x = zeros(1, number_of_samples);

% ================= DISPLAY SAMPLING INFO =================
disp("===== Sampling Information =====");
disp("Sampling Frequency (Fs): " + Fs + " Hz");
disp("Sampling Rate: " + Fs + " samples/second");
disp("Number of Samples (N): " + number_of_samples);
disp("Total Capture Time: " + T_total + " seconds");
disp("================================");

disp("Acquiring audio samples...");

% ================= DATA ACQUISITION =================
for n = 1:number_of_samples
    x(n) = str2double(readline(s));
end

disp("Audio capture complete.");

clear s;   % Release COM port

%% ================= WINDOW 1 =================
figure(1);
plot(t, x, 'LineWidth', 1);
xlabel('Time (seconds)');
ylabel('Amplitude');
title('Input Analog Audio Signal (Continuous Representation)');
grid on;

%% ================= WINDOW 2 =================
figure(2);
stem(t, x, 'filled');
xlabel('Time (seconds)');
ylabel('Amplitude');
title('Output Discrete-Time Audio Samples');
grid on;
