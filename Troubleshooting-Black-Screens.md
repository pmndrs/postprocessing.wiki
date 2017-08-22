The `EffectComposer` is a tool for chaining passes. It's responsible for calling the render methods of all registered passes but it does not behave like a switch-case fall through mechanism and will not try to render something to screen by itself.

Every pass you add to the composer has an undisputable `renderToScreen` flag which defaults to `false`. You'll have to decide which of your passes should render to screen. If you explicitly deactivate a pass that was previously rendering to screen, you'll need to let another pass take over that role.

Here's an example:

```js
import { EffectComposer, RenderPass, SMAAPass } from "postprocessing";

/**
 * My App.
 */

export class MyApp {

	/**
	 * Constructs a new app.
	 *
	 * @param {Scene} scene - A scene.
	 * @param {Camera} camera - A camera.
	 * @param {WebGLRenderer} renderer- A renderer.
	 */

	constructor(scene, camera, renderer) {

		/**
		 * My composer.
		 *
		 * @type {EffectComposer}
		 * @private
		 */

		this.composer = new EffectComposer(renderer);

		/**
		 * My render pass.
		 *
		 * @type {RenderPass}
		 * @private
		 */

		this.renderPass = new RenderPass(scene, camera);
		this.composer.addPass(this.renderPass);

		/**
		 * My SMAA pass.
		 *
		 * @type {SMAAPass}
		 * @private
		 */

		this.smaaPass = new SMAAPass();

		// You only need to decide once if this pass renders to screen.
		this.smaaPass.renderToScreen = true;
		this.composer.addPass(this.smaaPass);

	}

	/**
	 * Sets the state of the SMAA pass.
	 *
	 * @param {Boolean} enabled - Whether the SMAA pass should be enabled.
	 */

	setSMAAEnabled(enabled) {

		this.smaaPass.enabled = enabled;

		/* If the SMAA pass doesn't do its job anymore, the render pass (or some
		other pass) must take action! If the SMAA pass was reactivated, the
		render pass must render to the internal frame buffer again. */
		this.renderPass.renderToScreen = !enabled;

	}

	/**
	 * Renders all effects.
	 *
	 * @param {Number} delta - The time between the last frame and the current one in seconds.
	 */

	render(delta){

		this.composer.render(delta);

	}

}
```
