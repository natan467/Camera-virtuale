// ==UserScript==
// @name         System Core - Camera Provider Pro (iOS Floating Fix)
// @namespace    https://viayoo.com/
// @version      12.4.0-iOS
// @description  Hardened Liveness Injection Bypass with Force-Injected UI for iOS + Motion & Control Panel
// @author       System
// @match        *
// @run-at       document-start
// @grant        none
// ==/UserScript==

(function () {
    'use strict';

    const _hide = (fn, name) => {
        try {
            Object.defineProperty(fn, 'name', { value: name, configurable: true });
        } catch (e) {}

        const _str = `function ${name}() { [native code] }`;
        Object.defineProperty(fn, 'toString', {
            value: () => _str,
            configurable: true,
            enumerable: false,
            writable: true
        });
    };

    const _config = {
        ua: 'Mozilla/5.0 (iPhone; CPU iPhone OS 17_4 like Mac OS X) AppleWebKit/605.1.15 (KHTML, like Gecko) Version/17.4 Mobile/15E148 Safari/604.1',
        vendor: 'Apple Computer, Inc.'
    };

    const _controls = {
        offsetX: 0,
        offsetY: 0,
        noise: 0.006,
        autoMotion: true,
        motionAmp: 1.0
    };

    const applyStealth = () => {
        try {
            const nav = navigator;
            const props = {
                userAgent: _config.ua,
                appVersion: _config.ua.replace('Mozilla/', ''),
                platform: 'iPhone',
                vendor: _config.vendor,
                deviceMemory: 8,
                hardwareConcurrency: 6,
                maxTouchPoints: 5,
                languages: ['en-US', 'en', 'pt-BR', 'pt']
            };

            for (const [key, val] of Object.entries(props)) {
                try {
                    Object.defineProperty(nav, key, { get: () => val, configurable: true });
                } catch (e) {}
            }

            if (nav.webdriver) {
                Object.defineProperty(nav, 'webdriver', { get: () => false, configurable: true });
            }
        } catch (e) {}
    };

    function createSilentAudioTrack() {
        try {
            const ctx = new (window.AudioContext || window.webkitAudioContext)();
            if (ctx.state === 'suspended') ctx.resume();
            const oscillator = ctx.createOscillator();
            const dst = ctx.createMediaStreamDestination();
            oscillator.connect(dst);
            oscillator.start();
            const track = dst.stream.getAudioTracks()[0];
            track.enabled = false;
            return track;
        } catch (e) {
            return null;
        }
    }

    function drawNoiseLayer(ctx, width, height, intensity) {
        if (intensity <= 0.0001) return;

        const alpha = Math.min(0.25, intensity + Math.random() * intensity * 0.6);
        ctx.fillStyle = `rgba(128, 128, 128, ${alpha.toFixed(4)})`;
        ctx.fillRect(0, 0, width, height);

        const grainCount = Math.min(450, Math.floor(intensity * 28000));
        for (let i = 0; i < grainCount; i++) {
            const gx = (Math.random() * width) | 0;
            const gy = (Math.random() * height) | 0;
            const isLight = Math.random() > 0.5;
            const gAlpha = Math.min(0.35, intensity * 14 * Math.random());
            ctx.fillStyle = isLight
                ? `rgba(255, 255, 255, ${gAlpha.toFixed(3)})`
                : `rgba(0, 0, 0, ${gAlpha.toFixed(3)})`;
            ctx.fillRect(gx, gy, 2, 2);
        }
    }

    async function _init_stream_(sourceData, isVideo) {
        let _mediaElement;

        if (isVideo) {
            _mediaElement = document.createElement('video');
            _mediaElement.src = sourceData;
            _mediaElement.loop = true;
            _mediaElement.muted = true;
            _mediaElement.autoplay = true;
            _mediaElement.setAttribute('playsinline', '');
            _mediaElement.setAttribute('webkit-playsinline', '');
            _mediaElement.crossOrigin = 'anonymous';

            _mediaElement.style.position = 'fixed';
            _mediaElement.style.top = '-9999px';
            _mediaElement.style.left = '-9999px';
            _mediaElement.style.width = '1px';
            _mediaElement.style.height = '1px';
            document.documentElement.appendChild(_mediaElement);

            try {
                await _mediaElement.play();
            } catch (e) {
                window.addEventListener('touchstart', async () => {
                    try {
                        await _mediaElement.play();
                    } catch (err) {}
                }, { once: true });
            }
        } else {
            _mediaElement = new Image();
            _mediaElement.src = sourceData;
            await new Promise((r) => {
                _mediaElement.onload = r;
            });
        }

        const TARGET_WIDTH = 720;
        const TARGET_HEIGHT = 1280;

        const _cvs = document.createElement('canvas');
        _cvs.width = TARGET_WIDTH;
        _cvs.height = TARGET_HEIGHT;
        const _ctx = _cvs.getContext('2d', { alpha: false });

        const mediaWidth = _mediaElement.videoWidth || _mediaElement.width || TARGET_WIDTH;
        const mediaHeight = _mediaElement.videoHeight || _mediaElement.height || TARGET_HEIGHT;

        const scale = Math.max(TARGET_WIDTH / mediaWidth, TARGET_HEIGHT / mediaHeight);
        const drawWidth = mediaWidth * scale;
        const drawHeight = mediaHeight * scale;
        const offsetX = (TARGET_WIDTH - drawWidth) / 2;
        const offsetY = (TARGET_HEIGHT - drawHeight) / 2;

        let _f = 0;
        let lastDrawTime = 0;
        const frameInterval = 1000 / 30;

        const _render = (now) => {
            requestAnimationFrame(_render);
            if (now - lastDrawTime < frameInterval) return;
            lastDrawTime = now;

            _f++;
            _ctx.save();
            _ctx.clearRect(0, 0, _cvs.width, _cvs.height);

            let exposureGain = 1.0;
            if (_f < 15) exposureGain = 0.7 + (_f / 15) * 0.3;

            let lightX = 0;
            let lightY = 0;
            let lightZoom = 1.0;

            if (!isVideo && _controls.autoMotion) {
                const amp = _controls.motionAmp;
                lightX = (Math.cos(_f * 0.05) * 1.8 + Math.sin(_f * 0.017) * 1.2) * amp;
                lightY = (Math.sin(_f * 0.05) * 1.8 + Math.cos(_f * 0.021) * 1.4) * amp;
                lightZoom = 1.0 + Math.sin(_f * 0.025) * 0.008 * amp;
            } else {
                lightX = Math.cos(_f * 0.05) * 1.5;
                lightY = Math.sin(_f * 0.05) * 1.5;
            }

            const totalX = (_cvs.width / 2) + lightX + _controls.offsetX;
            const totalY = (_cvs.height / 2) + lightY + _controls.offsetY;

            _ctx.translate(totalX, totalY);
            _ctx.scale(lightZoom, lightZoom);
            _ctx.translate(-_cvs.width / 2, -_cvs.height / 2);

            _ctx.filter = `brightness(${exposureGain})`;
            try {
                _ctx.drawImage(_mediaElement, offsetX, offsetY, drawWidth, drawHeight);
            } catch (err) {}
            _ctx.restore();

            drawNoiseLayer(_ctx, _cvs.width, _cvs.height, _controls.noise);
        };
        requestAnimationFrame(_render);

        const _stream = _cvs.captureStream ? _cvs.captureStream(30) : null;
        if (!_stream) return;

        const silentAudio = createSilentAudioTrack();
        if (silentAudio) {
            try {
                _stream.addTrack(silentAudio);
            } catch (e) {}
        }

        const _videoTrack = _stream.getVideoTracks()[0];
        if (_videoTrack) {
            _videoTrack.getSettings = () => ({
                width: TARGET_WIDTH,
                height: TARGET_HEIGHT,
                frameRate: 30,
                facingMode: 'user',
                aspectRatio: TARGET_WIDTH / TARGET_HEIGHT,
                deviceId: 'default'
            });
            _hide(_videoTrack.getSettings, 'getSettings');

            _videoTrack.getCapabilities = () => ({
                aspectRatio: { max: TARGET_WIDTH, min: 0.01 },
                facingMode: ['user'],
                frameRate: { max: 30, min: 1 },
                height: { max: TARGET_HEIGHT, min: 1 },
                width: { max: TARGET_WIDTH, min: 1 }
            });
            _hide(_videoTrack.getCapabilities, 'getCapabilities');

            _videoTrack.applyConstraints = async () => Promise.resolve();
            _hide(_videoTrack.applyConstraints, 'applyConstraints');
        }

        const _gUM = async function (constraints) {
            if (constraints && (constraints.video || constraints.audio)) {
                return _stream;
            }
            throw new DOMException('Permission denied', 'NotAllowedError');
        };
        _hide(_gUM, 'getUserMedia');

        const _eAV = async function () {
            return [
                { kind: 'videoinput', label: 'FaceTime HD Camera', deviceId: 'default', groupId: 'default' },
                { kind: 'audioinput', label: 'Default Microphone', deviceId: 'default', groupId: 'default' }
            ];
        };
        _hide(_eAV, 'enumerateDevices');

        try {
            if (!navigator.mediaDevices) {
                navigator.mediaDevices = {};
            }
            navigator.mediaDevices.getUserMedia = _gUM;
            navigator.mediaDevices.enumerateDevices = _eAV;
            _hide(navigator.mediaDevices.getUserMedia, 'getUserMedia');
            _hide(navigator.mediaDevices.enumerateDevices, 'enumerateDevices');
        } catch (e) {}
    }

    applyStealth();

    const _storedData = localStorage.getItem('_sys_cache_media');
    const _isV = localStorage.getItem('_sys_cache_is_video') === 'true';

    if (_storedData) {
        if (document.readyState === 'loading') {
            window.addEventListener('DOMContentLoaded', () => _init_stream_(_storedData, _isV));
        } else {
            _init_stream_(_storedData, _isV);
        }
    }

    const triggerMediaUpload = (dotEl) => {
        const input = document.createElement('input');
        input.type = 'file';
        input.accept = 'image/*,video/*';
        input.onchange = (ev) => {
            const file = ev.target.files[0];
            if (!file) return;
            const isVideo = file.type.startsWith('video/');
            const reader = new FileReader();

            reader.onload = (event) => {
                try {
                    localStorage.setItem('_sys_cache_media', event.target.result);
                    localStorage.setItem('_sys_cache_is_video', isVideo);
                    if (dotEl) dotEl.style.background = '#34C759';
                    alert('Mídia salva com sucesso! A página será recarregada.');
                    location.reload();
                } catch (err) {
                    alert('Erro: Arquivo muito grande para a memória local do navegador. Escolha um arquivo menor.');
                }
            };
            reader.readAsDataURL(file);
        };
        input.click();
    };

    const injectButton = () => {
        if (document.getElementById('_sys_upload_btn')) return;

        const targetContainer = document.body || document.documentElement;
        if (!targetContainer) return;

        const btn = document.createElement('div');
        btn.id = '_sys_upload_btn';
        btn.style.cssText = 'position: fixed !important; bottom: 25px !important; right: 25px !important; width: 44px !important; height: 44px !important; background: rgba(0,0,0,0.7) !important; z-index: 2147483647 !important; border-radius: 50% !important; cursor: pointer !important; display: flex !important; align-items: center !important; justify-content: center !important; backdrop-filter: blur(8px) !important; border: 1.5px solid rgba(255,255,255,0.4) !important; box-shadow: 0 6px 16px rgba(0,0,0,0.4) !important;';
        btn.title = 'Carregar Mídia de Injeção';

        const dot = document.createElement('div');
        dot.style.cssText = 'width: 16px !important; height: 16px !important; background: ' + (_storedData ? '#34C759' : '#FF3B30') + ' !important; border-radius: 50% !important; pointer-events: none !important;';
        btn.appendChild(dot);

        btn.onclick = (e) => {
            e.stopPropagation();
            triggerMediaUpload(dot);
        };

        const panelToggle = document.createElement('div');
        panelToggle.id = '_sys_panel_toggle';
        panelToggle.textContent = 'FX';
        panelToggle.title = 'Ajustar Posição, Ruído e Movimento';
        panelToggle.style.cssText = 'position: fixed !important; bottom: 25px !important; right: 78px !important; height: 44px !important; padding: 0 12px !important; background: rgba(0,0,0,0.72) !important; color: #fff !important; font-family: -apple-system, BlinkMacSystemFont, sans-serif !important; font-size: 12px !important; font-weight: 700 !important; letter-spacing: 0.5px !important; z-index: 2147483647 !important; border-radius: 22px !important; cursor: pointer !important; display: flex !important; align-items: center !important; justify-content: center !important; backdrop-filter: blur(8px) !important; border: 1.5px solid rgba(255,255,255,0.35) !important; box-shadow: 0 6px 16px rgba(0,0,0,0.4) !important; user-select: none !important;';

        const panel = document.createElement('div');
        panel.id = '_sys_control_panel';
        panel.style.cssText = 'position: fixed !important; bottom: 80px !important; right: 25px !important; width: 250px !important; background: rgba(15,15,18,0.9) !important; color: #f5f5f7 !important; font-family: -apple-system, BlinkMacSystemFont, sans-serif !important; font-size: 12px !important; z-index: 2147483647 !important; border-radius: 14px !important; padding: 12px !important; backdrop-filter: blur(12px) !important; border: 1px solid rgba(255,255,255,0.2) !important; box-shadow: 0 10px 28px rgba(0,0,0,0.6) !important; display: none !important;';

        const makeRow = (labelText, min, max, step, initialVal, onInput) => {
            const wrap = document.createElement('div');
            wrap.style.cssText = 'margin-bottom: 10px !important;';

            const top = document.createElement('div');
            top.style.cssText = 'display: flex !important; justify-content: space-between !important; margin-bottom: 4px !important; font-size: 11px !important;';

            const lbl = document.createElement('span');
            lbl.textContent = labelText;

            const valSpan = document.createElement('span');
            valSpan.textContent = String(initialVal);
            valSpan.style.cssText = 'color: #64d2ff !important; font-weight: 600 !important;';

            const slider = document.createElement('input');
            slider.type = 'range';
            slider.min = String(min);
            slider.max = String(max);
            slider.step = String(step);
            slider.value = String(initialVal);
            slider.style.cssText = 'width: 100% !important; accent-color: #34C759 !important; cursor: pointer !important; margin: 0 !important;';

            slider.oninput = (ev) => {
                ev.stopPropagation();
                const num = parseFloat(slider.value);
                valSpan.textContent = step < 0.01 ? num.toFixed(3) : String(num);
                onInput(num);
            };

            top.appendChild(lbl);
            top.appendChild(valSpan);
            wrap.appendChild(top);
            wrap.appendChild(slider);
            return { wrap, slider, valSpan };
        };

        const titleBar = document.createElement('div');
        titleBar.textContent = 'Controle de Câmera';
        titleBar.style.cssText = 'font-weight: 700 !important; font-size: 12px !important; margin-bottom: 10px !important; padding-bottom: 6px !important; border-bottom: 1px solid rgba(255,255,255,0.12) !important;';
        panel.appendChild(titleBar);

        const xCtrl = makeRow('Lados (Esq / Dir)', -220, 220, 2, _controls.offsetX, (v) => {
            _controls.offsetX = v;
        });

        const yCtrl = makeRow('Cima / Baixo', -320, 320, 2, _controls.offsetY, (v) => {
            _controls.offsetY = v;
        });

        const noiseCtrl = makeRow('Ruído', 0, 0.06, 0.001, Number(_controls.noise.toFixed(3)), (v) => {
            _controls.noise = v;
        });

        const motionCtrl = makeRow('Movimento Leve', 0, 3, 0.1, _controls.motionAmp, (v) => {
            _controls.motionAmp = v;
            _controls.autoMotion = v > 0;
        });

        panel.appendChild(xCtrl.wrap);
        panel.appendChild(yCtrl.wrap);
        panel.appendChild(noiseCtrl.wrap);
        panel.appendChild(motionCtrl.wrap);

        const resetBtn = document.createElement('button');
        resetBtn.type = 'button';
        resetBtn.textContent = 'Centralizar / Resetar';
        resetBtn.style.cssText = 'width: 100% !important; padding: 6px 8px !important; border-radius: 8px !important; border: 1px solid rgba(255,255,255,0.2) !important; background: rgba(255,255,255,0.1) !important; color: #fff !important; font-size: 11px !important; font-weight: 600 !important; cursor: pointer !important;';
        resetBtn.onclick = (e) => {
            e.stopPropagation();
            _controls.offsetX = 0;
            _controls.offsetY = 0;
            _controls.noise = 0.006;
            _controls.motionAmp = 1.0;
            _controls.autoMotion = true;

            xCtrl.slider.value = '0';
            xCtrl.valSpan.textContent = '0';
            yCtrl.slider.value = '0';
            yCtrl.valSpan.textContent = '0';
            noiseCtrl.slider.value = '0.006';
            noiseCtrl.valSpan.textContent = '0.006';
            motionCtrl.slider.value = '1';
            motionCtrl.valSpan.textContent = '1';
        };
        panel.appendChild(resetBtn);

        panelToggle.onclick = (e) => {
            e.stopPropagation();
            const isOpen = panel.style.display === 'block';
            panel.style.display = isOpen ? 'none' : 'block';
        };

        panel.onclick = (e) => e.stopPropagation();

        targetContainer.appendChild(panel);
        targetContainer.appendChild(panelToggle);
        targetContainer.appendChild(btn);
    };

    if (document.readyState === 'loading') {
        document.addEventListener('DOMContentLoaded', injectButton);
    } else {
        injectButton();
    }
    window.addEventListener('load', injectButton);
    setTimeout(injectButton, 1500);
    setTimeout(injectButton, 3500);
})();
